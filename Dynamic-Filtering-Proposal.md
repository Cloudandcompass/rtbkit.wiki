# Problem Statement #

The current filtering scheme is a monolithic function where we read a set of predefined filtering criteria specified in various formats (segment filters, include/exclude, regex, size filters, etc.) and apply them in a static order. This scheme has several problems:

* It's error prone: the agent configuration contains various
* It's difficult to extend: requires the modification of a monolithic function and modification to a predetermined interface.
* It's inflexible: all filters have to be executed regardless of whether they are needed for the current set of agents or not.
* It doesn't scale with the number of agents: requires that we iterate over every agent configuration for each bid request it receives.
* It's the biggest bottleneck: filtering consistently occupies the top spot in perf metrics taken on production routers.

There are two major directions we can take which revolve around how the agent configuration is specified and influences the format of the internal bid request object and the filtering algorithms involved. We will propose each solutions in turn along with an analysis of their impacts.


# Sparse Matrix Filtering #

This first filtering scheme comes from the desire to have a single unified format to specify all filters in the agent configuration. To do this we first need to express all bid requests in a unified format which can be interpreted by our uniform filter. The unification of the internal bid requests and agent configuration format has some nice side effects:

* Format of agent configurations are now much simpler and can easily be consumed by third-party libraries.
* The internal bid request format can be filtered on any exchange specific fields without having to extend the bid request object.

## Sparse Matrix ##

The unified format we settled are segments which can easily be used to express most (but not all) filters we're interested in. Unfortunately using a map of strings to strings or integer could prove to be quite slow because of all the string manipulations that would be required. Fortunately, we can use a more efficient representation to create lightning fast filters: sparse matrix.

![Sparse matrix representation](images/segment-as-sparse-matrix.png)

The idea is to hash the keys and values into 64bit integers as shown in the picture above. A simple implementation of this sparse matrix would be to use a simple hash map of integers to a hash set of integers which can be implemented pretty effeciently.

Converting bid requests to this sparse matrix is relatively straight forward and could even be automated through RTBKit's reflection mechanism. For agent configurations, there's several directions we could take to describe the filters but they all boil down to defining a boolean expression of values for each segments.

As an example, let's take our current include/exclude filter for segments (we'll ignore `excludeIfNotPresent` for now) which boils down to the following boolean expression:

```c++
    value.contains-any(includes) && ~value.contains-any(excludes)
```
This filter could be implemented as two sparse matrix: one for the includes and one for the excludes. These sparse matrix could then be combined using the boolean expression described above to determine whether a bid request passes the filter or not. A sample implementation is available [here](https://github.com/rtbkit/rtbkit/blob/ef8d34d54c7f4220c48c8a6791113be73481a4cb/plugins/filters/basic_filters.cc).

Note that there's a bit of an ongoing debate as to whether this a good filter to use everywhere as it does contain quite a few edge cases (see the [segment filtering test](https://github.com/rtbkit/rtbkit/blob/master/testing/static_filtering_test.cc#L141))  which can be difficult to get right.

## Dynamic Filters ##

So far we've only addressed static filters which come directly from the bid request. What about augmentors or more complex regex filters?

For augmentors, the filters are already set up as segment filters so leap is pretty easy to take. Note that while we could apply the filter on the combined the sparse matrix of both the static filters and the augmentation filters, this is a bad idea because it would require sending every bid request to the augmentor which would be a scalability nightmare. Instead we'll create 2 sets of filters, one for the static filters which can be evaluated early and one for the augmentation filters which would be evaluated before sending the bid request to the agents.

Regex filters and the other hand don't seem to fit at all with segment filtering. So we're boned right? Well not quite since most of our current regex filters were only place to emulate boolean logic. Take the language filter as example where they would usually take this form `^FR|EN$` and could easily be converted into an include filter for `FR` or `EN`. In other cases like urls, we could transform the url into several segments by applying various level of canonilization. As an example, `http://foo.bar.com/folder?arg=value` could generate the following segments:

```
	http://foo.bar.com/folder?arg=value
	foo.bar.com/folder?arg=value
	foo.bar.com/folder
	foo.bar.com
	bar.com
```

Unfortunately, the number of possible combination to generate could quickly grow out control for some filter types. This is where we need dynamic segments. The idea is that when we execute the dynamic filters for a set segments we would first execute a set of functions that would generate the various segments which would then be progressively be filtered using the same mechanism as the static filters. As an example, a complex url regex could generate a segment with the value `pass` or `fail`. Note that the the sparse matrics for dynamic filters would be kept seperate from the other sparse matrixes for the same reasons as stated for the augmentation filters.

## Round-up ##

Advantages:

* Single point of optimization for all RTBKit filters. In other words there's a single filter we need to optimize to ensure that all RTBKit filtering is fast.
* Normalizes the bid request for downstream users. As an example, machine learning can be efficiently implemented on top of the sparse matrix.
* Exchange connectors can now easily extend the internal bid request representation to support exchange specific fields that can in turn be used to filter.
* Agent configurations are uniform and the interface is stable across all RTBKit users. This enables third-party tools to be developped for RTBKit which will be compatible across the entire RTBKit user base.

Disadvantages:

* Filters that would otherwise be simple, become difficult to express as segment filters. HourOfTheWeek is a good example.
* Breaks backwards compatibility for the agent configuration.
* Requires that the segmentization be applied in the exchange connectors which breaks backwards compatibility (not a big deal at this stage).


# Filtering Framework #

The idea is to break up the old monolithic filtering function into many smaller filtering objects with a common interface. We then assemble these filters into a dynamic pool which represent the filters required by the currently live set of agent configurations.

Each filters would take a bid request as input and output the set of agent configuration that matches the bid request.
The picture below gives an overview of how the main filtering loop would work.

![Filtering framework](images/dynamic-filter-proposal.png)


# Recommendation #

First off, pieces of both filtering schemes is likely to end up in the final solution. What we really need to decide on is whether we want a uniform or user defined agent configuration. The decision will heavily influence the direction of RTBKit so we do require a

