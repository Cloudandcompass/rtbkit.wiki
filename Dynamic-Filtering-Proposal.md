This document is a work in progress and will probably undergo several radical changes before it is considered worthy. You have been warned.

Since not everyone might make it to the recommendation section, there's a rather important aspect to this proposal that needs to be pointed out:

    We recommend that all existing filters will be deprecated except for the segment filters.

Read on to know our rational behind this decision.

# Problem Statement #

The current filtering scheme is a monolithic function where we read a set of predefined filtering criteria specified in various formats (segment filters, include/exclude, regex, size filters, etc.) and apply them in a static order. This scheme has several problems:

* **It's difficult to extend**: requires the modification of a monolithic function and modification to a predetermined interface.
* **It's inflexible**: all filters have to be executed regardless of whether they are needed for the current set of agents or not.
* **It doesn't scale with the number of agents**: requires that we iterate over every agent configuration for each bid request it receives.
* **It's the biggest bottleneck**: filtering consistently occupies the top spot in perf metrics taken on production routers.

There are two major directions we can take which revolve around how the agent configuration is specified and influences the format of the internal bid request object and the filtering algorithms involved. We will propose each solutions in turn along with an analysis of their impacts.


# Sparse Matrix Filtering #

This first filtering scheme comes from the desire to have a single unified format to specify all filters in the agent configuration. To do this we first need to express all bid requests in a unified format which can be interpreted by our uniform filter. The unification of the internal bid requests and agent configuration format has some nice side effects:

* Format of agent configurations are now much simpler and can easily be consumed by third-party libraries.
* The internal bid request format can be filtered on any exchange specific fields without having to extend the bid request object. Note that, while this problem is unrelated to filtering, it's still a problem that will have to be solved at some point in RTBKit.

## Sparse Matrix ##

The unified format we settled are segments which can easily be used to express most (but not all) filters we're interested in. Unfortunately using a map of strings to strings or integer could prove to be quite slow because of all the string manipulations that would be required. Fortunately, we can use a more efficient representation to create lightning fast filters: sparse matrix.

![Sparse matrix representation](images/segment-as-sparse-matrix.png)

The idea is to hash the keys and values into 64bit integers as shown in the picture above. A simple implementation of this sparse matrix would be to use a simple hash map of integers to a hash set of integers which can be implemented pretty efficiently.

Converting bid requests to this sparse matrix is relatively straight forward and could even be automated through RTBKit's reflection mechanism. For agent configurations, there's several directions we could take to describe the filters but they all boil down to defining a boolean expression of values for each segments.

As an example, let's take our current include/exclude filter for segments (we'll ignore `excludeIfNotPresent` for now) which boils down to the following boolean expression:

```c++
value.contains-any(includes) && ~value.contains-any(excludes)
```

`\todo This example is kinda crummy. Make a more fullfledge example with possible.`

This filter could be implemented as two sparse matrix: one for the includes and one for the excludes. These sparse matrix could then be combined using the boolean expression described above to determine whether a bid request passes the filter or not.

Note that there's a bit of an ongoing debate as to whether this a good filter to use everywhere as it does contain quite a few edge cases (see the [segment filtering test](https://github.com/rtbkit/rtbkit/blob/master/testing/static_filtering_test.cc#L141))  which can be difficult to get right.

## Dynamic Filters ##

So far we've only addressed static filters which come directly from the bid request. What about augmentors or more complex regex filters?

For augmentors, the filters are already set up as segment filters so leap is pretty easy to take. Note that while we could apply the filter on the combined the sparse matrix of both the static filters and the augmentation filters, this is a bad idea because it would require sending every bid request to the augmenter which would be a scalability nightmare. Instead we'll create 2 sets of filters, one for the static filters which can be evaluated early and one for the augmentation filters which would be evaluated before sending the bid request to the agents.

`\todo The word boned did not pass the corporate censorship filters (aka the anti-fun cabal). Replace it.`

Regex filters and the other hand don't seem to fit at all with segment filtering. So we're boned right? Well not quite since most of our current regex filters were only place to emulate boolean logic. Take the language filter as example where they would usually take this form `^FR|EN$` and could easily be converted into an include filter for `FR` or `EN`. In other cases like urls, we could transform the url into several segments by applying various level of canonization. As an example, `http://foo.bar.com/folder?arg=value` could generate the following segments:

    http://foo.bar.com/folder?arg=value
    foo.bar.com/folder?arg=value
    foo.bar.com/folder
    foo.bar.com
    bar.com

Unfortunately, the number of possible combination to generate could quickly grow out control for some filter types. This is where we need dynamic segments. The idea is that when we execute the dynamic filters for a set segments we would first execute a set of functions that would generate the various segments which would then be progressively be filtered using the same mechanism as the static filters. As an example, a complex url regex could generate a segment with the value `pass` or `fail`. Note that the the sparse matrices for dynamic filters would be kept separate from the other sparse matrices for the same reasons as stated for the augmentation filters.

`\todo More fleshed example of the url regex filter. Step by step sort of thing. The result is expressed as a segment so the categorization by that regex is to express the filter in a segment compatible fashion and so that the categorization is available to the bidding agents.`

## Unresolved Issues ##

How would you express segments for multiple ad spots? My guess is that you'd have segments per adspots.
The same applies to any nested structures within the bid request object that contains an array of things. For example, userIds restrictions, bidCurrencies, etc.

## Conclusions ##

**Advantages**:

* Single point of optimization for all RTBKit filters. In other words there's a single filter we need to optimize to ensure that all RTBKit filtering is fast.
* Normalizes the bid request for downstream users. As an example, machine learning can be efficiently implemented on top of the sparse matrix.
* Exchange connectors can now easily extend the internal bid request representation to support exchange specific fields that can in turn be used to filter.
* Agent configurations are uniform and the interface is stable across all RTBKit users. This enables third-party tools to be developed for RTBKit which will be compatible across the entire RTBKit user base.

**Disadvantages**:

* Filters that would otherwise be simple, become difficult to express as segment filters. HourOfTheWeek is a good example.
* Breaks backwards compatibility for the agent configuration.
* Requires that the segmentation be applied in the exchange connectors which breaks backwards compatibility (not a big deal at this stage).


# Filtering Framework #

This filtering comes from the idea that we should give full control to the user's of RTBKit over the format of the agent configuration. To do this, we need to develop a filtering framework capable of handling a wide range of filter types while still allowing for efficient filtering.

Note that an ongoing proof of concept can be found in the [dynamic-filters](https://github.com/rtbkit/rtbkit/tree/dynamic-filters) branch.

## Framework Overview ##

The idea is to break up the old monolithic filtering function into many smaller filtering objects with a common interface. We then assemble these filters into a dynamic pool which represent the filters required by the currently live set of agent configurations. Each filters would take a bid request as input and output the set of agent configuration that matches the bid request. The picture below gives an overview of how the main filtering loop would work.

![Filtering framework](images/dynamic-filter-proposal.png)

The filtering framework consists of a set of filter functions which take a bid request and output a set of configs that match the bid request. The output of each filter is successively combined with each other using the intersect operator until the set of configuration is either empty or we run out of filters to apply.

While performance improvements will be explored in the next two sections, there are still many advantages to this filtering framework:

1. Filters are simple self-contained units which makes them easier to reason about and test.
2. The available filter pool can be easily extended to adapt to future requirements.
4. Makes it easier to experiment with filters. For example, it's possible to implement the sparse matrix on top of this framework.

Note that I've not mentioned any performance improvements. While that will be explored in the next two sections, I still believe that the increased flexibility by itself makes it worthwhile to implement. Also note that our old monolithic filtering scheme could be implemented within this new framework which makes the transition far more gentle.

## Performance Improvements ##

As is, the proposed scheme is no more scalable then the current scheme because a naive filter implementation would still need iterate over every configuration to apply the filters. So where's our gain?

1. Filters that are not required by a user or a set of configurations are not executed.
2. We can easily modify the order in which the filters are executed such that filters that are more likely to lead to an empty set are executed earlier. The order can even be adapted at runtime using live stats.
3. If we allow for pre-processing of configurations, all filters that can be expressed as a segment filter can be reduced to far simpler expression.

Point 3. might be a little surprising so here's a quick example of how the language filter could be expressed:

```c++
typedef bitset<256> ConfigSet;
struct LanguageFilter
{
    map<string, ConfigSet> data;
    void addConfig(const AgentConfig& config, unsigned configIndex)
    {
        for (const auto& lang : config.languages)
            data[lang].set(configIndex);
    }
    ConfigSet filter(const BidRequest& br)
    {
        return data[br.language];
    }
}
```

The addConfig function is called whenever a new config is added to the router and updates a filter cache to indicate that a given config is associated with a given language. Now that we have this cache, all that remains to do during filtering is do quick look-ups for the corresponding bitset in our cache and we're done. The biggest performance improvement here is that filtering will not be affected if the number of agents grows since each new agent configuration is processed once outside of the main filtering threads.

Notice that the previous example treats its config sets as bit sets. This makes the intersect operation of the main filtering loop extremely fast since it can be implemented as a simple AND of the various outputs of the filters. Using bitsets is possible because it's very easy to associate a unique sequence id to a configuration even if we have to recycle indexes.

## Agent Configuration ##

This is where the dynamic nature of the filtering framework truly shines. If we were to associate each filter with a set of attribute within the agent configuration, we would be able to dynamically determine the exact set of filters required to cover every agent configuration. Furthermore, if we were to do-away with the pre-defined settings within the agent configuration, users of RTBKit would be able to define their own custom filters and associated agent configurations and RTBKit would automatically adjust the filter set accordingly. Simple and powerful.

This does have major downsides:
* We can't assume that any RTBKit installation will have a uniform agent configuration which makes it difficult to create third-party utilities that produces agent configuration.
* Give your users a gun and they're guaranteed to shoot themselves in the foot. In other words, creating efficient filters is not trivial and this opens the door for lots of support headaches. This is even more of an issue since we've established in the sparse matrix section that it's possible to support most types of filtering that users care about using predefined filters.

## Conclusions ##

**Advantages**
* Self-contained filters allows for a more configurable, malleable and extensible filter setup.
* Dynamic set of filters allows for runtime adaptation of the filter pool.
* Agent configuration pre-processing allows filtering to scale independently of the number of agents.
* Can express any type of filters.

**Disadvantages**
* Uncontrolled agent configuration API can be a support nightmare.
* Maintaining a dynamic filter pool introduces overhead in the filtering due to indirections and synchronization.
* Additional pre-processing of agent configuration could overload the main router loop.

# Recommendation #

First off, pieces of both filtering schemes is likely to end up in the final solution. What we really need to decide on is whether we want a uniform or user defined agent configuration. The decision will heavily influence the direction of RTBKit so careful consideration is required. Datacratic's recommendation is to use a set of predefined filters to avoid the support nightmares that a free-form interface would present while also allowing for third-party utilities to easily ingest agent configurations.

What's left is to decide which piece of both proposals will make it into the final solution. First off, segment filtering can be efficiently implemented as bitops and cache look-ups (an early proof of concept is available [here](https://github.com/rtbkit/rtbkit/blob/ef8d34d54c7f4220c48c8a6791113be73481a4cb/plugins/filters/basic_filters.cc)). This implies that sparse matrix filtering can be implemented efficiently on top of this framework and will therefor scale independently with the number of agents. We will therefor use the sparse matrix proposal in its entirety and build it on top of the filtering framework.

While the dynamic nature of the filtering framework is no longer as appealing, it still allows a convenient mechanism for pre-processing agent configurations which is a requirement of the sparse matrix filter. The framework also provides a smoother transition to the new system since the old filters can all be implemented on top of the framework with minimal effort. The filtering framework also gives us a decent amount of future-proofing because it's flexible by nature. It will therefor always be possible to later allow for fully user controlled agent configuration if it's ever required.

This also means that all existing filters will be deprecated except for the segment filters.

As far as implementation time line is concerned, we'd start off by implementing the filtering framework then gradually move existing filters into it then start working on the sparse matrix filter.
