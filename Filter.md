In this wiki we'll briefly describe how to write a new static filter for RTBKit based on the filtering framework. You can find the rationale for the design of the filtering framework in the original [proposal](https://github.com/rtbkit/rtbkit/wiki/Filtering-Framework-Proposal).


# Introduction #

Static filtering in RTBKit has two goals: 1) determine which agent is interested in a bid request and 2) determine which creatives can be used to bid on a given impression. To help us out, RTBKit provides a flexible filtering framework that can derive 1) while calculating 2).

Since each filter can be executed on thousands of bid requests per second, it needs to be fast and scale as the number of agents registered to a router grows. To achieve this, the filtering framework allows filters to pre-process configs to build efficient look-up tables that use bitfields to quickly compose and manipulate sets of configurations and their creatives.

Note that static filters can only filter based on the content of the bid request and the agent configuration. To use external data for filtering you'll need to write an [augmentor](https://github.com/rtbkit/rtbkit/wiki/How-to-write-an-augmentor).


# Config Filter VS Creative Filter #

First step to building a filter is to determine whether you'll be filtering on creatives or on configurations. While both types resides on the same basic framework, creative filters have specialized utilities aimed at reducing the boiler-plate code to get up and running.

Creative filters should be used whenever a fitler requires information specific to creatives or impressions (format, position on the page, etc.). In this case your filter should derive from  [`CreativeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L26). Otherwise you should derive your filter from [`FilterBaseT`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L24).

Both these base classes uses the [curiously recurring template pattern](http://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) to keep boiler-plate code down to a minimum. Deriving from these base clases will look like this:

```c++
struct MyFilter : public FilterBaseT<MyFilter>
{
	static constexpr const char* name = "MyFilter";
    unsigned priority() const { return 10; }
	// ...
};
```

As you'll notice, the filter needs to provide a name (used to record metrics in graphite) and a priority (used to determine when the filter will be executed). The filters are sorted in ascending order by the router where the smallest priority is executed first. Note that the RTBKit filters have [preset priorities](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/priority.h).


# Basic Iterative Filter #

Since building filters using lookup tables and preprocessing can become pretty complicated, it's recommended that you start off with a simple iterative filter instead. An iterative filter is a filter that derives from either [`IterativeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L58) or [`CreativeIterativeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L70) and provides a simple interface that allows the filter to process one configuration/creative at a time and return a simple true or false result.

The following is a simple example where we want to keep only bid requests that have been tagged with a special id that matches a user-provided id. This is a pretty common scenario when filtering is done upstream of the RTBKit router which is only used for routing requests to agents.

```c++
struct MyIterativeFilter : public IterativeFilter<MyIterativeFilter>
{
	static constexpr const char* name = "MyIterativeFilter";
    unsigned priority() const { return 10; }
	bool filterConfig(FilterState& state, const AgentConfig& config) const
	{
		return state.request.ext["id"].asInt() == config.externalId;
	}
};
```

Note that creating an iterative creative filter is generally the same but you'll need to override the [`filterCreative`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L70) function instead which also provides the impression and the creative that is being filtered on.

For RTBKit to know about your filter, you'll need to register it with the [`FilterRegistry`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/common/filter.h#L520) like so:

```c++
namespace {
struct InitFilter
{
    InitFilter()
    {
        RTBKIT::FilterRegistry::registerFilter<MyIterativeFilter>();
    }
} initFilter;
} // namespace anonymous
```
This code has to be added in the filter source file, such as in RTBkit's own [`CreativeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/creative_filters.cc#L75) code.

As you can see, iterative filters are pretty easy to create. The downside is that it needs to apply the filter for every single configuration and creative which means that it doesn't scale too well when dealing with hundreds of configurations. That being said, it's still a good idea to start with a simple iterative filter and move on to an optimized filter (described below) if you notice performance problems.


# ConfigSet, CreativeMatrix and FilterState #

Optimized filters will usually base themselves on three building blocks: [`ConfigSet`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/common/filter.h#L34), [`CreativeMatrix`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/common/filter.h#L201) and [`FilterState`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/common/filter.h#L329).

Whenever a new configuration is added to a router, the filtering framework will automatically assign a unique id to that config. This id is used to construct and manipulate `ConfigSet` and `CreativeMatrix` objects. `ConfigSet` represents a set of configs by their ids and internally is implemented as a dynamic bitfield. `CreativeMatrix` represents the set of active creatives for each configuration and internally is implemented as a vector of `ConfigSet` objects. Both classes provide the basic set operands union (bitwise or), intersection (bitwise and) and difference (bitwise xor) along with negation (bitwise not).

Note that a frequent source of confusion with `CreativeMatrix` is that its index is creative major and config minor. In other words, to access the creative `i` of the config `j` on matrix `creatives` you would use the following: `creatives[i][j]`. Also note that the creative id is simply the index of the creative within the agent configuration.

Finally, [`FilterState`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/common/filter.h#L329) holds the current state of the filtering for a given bid request which includes: the bid request itself, the originating exchange connector, the current config set and a creative matrix for each impression of the bid request. The `narrow` functions are used to apply the intersect operand to either the creative matrices or the config set. Note that it's important to always call one of the narrow functions in your filter because you're otherwise not altering the state and therefore your filter has no effect. Also note that `FilterState` only provides intersect operands and it's therefore impossible to add a configuration that was filtered by a previous filter.


# Writing an Optimized Filter #

Now that we have our basic building blocks, we can go ahead and re-write our filter such that it pre-processes our configs.

```c++
struct MyFastFilter : public FilterBaseT<MyFastFilter>
{
	static constexpr const char* name = "MyFastFilter";
    unsigned priority() const { return 10; }

	std::unordered_map<unsigned, ConfigSet> data;

	void setConfig(unsigned cfgId, const AgentConfig& cfg, bool value)
	{
		data[cfg.externalId].set(cfgId, value);
	}

	bool filter(FilterState& state) const
	{
		auto& configs = data[state.request.ext["id"].asInt()];
		state.narrowConfig(configs);
	}
};
```

The `setConfig` function is called by the filtering framework whenever a new config is added or removed from the router. This allows us to preprocess the config before we start filtering. In this case we build a table where each external id is associated with the set of configs that contains that external id. When it's time to do the filtering, we simply look for the bid request id in the table and to get all the configs that are valid for that bid request. Finally, we filter out any configurations that don't contain our external id using the `narrowConfig` function.

The astute reader may have noticed that we're not using any locking to modify the internal state of the filter. The filtering framwork actually provides a completely thread-safe environment in which to write your filters such that you never have to worry about thread-safety. This is accomplished via [RCU](http://en.wikipedia.org/wiki/Read-copy-update) and requires that your filter be copyable and doesn't modify its state while filtering (hence the const on the filter function).

Additionally, the filtering framework also provides a set of graphite keys based on the filter name which gives you information about the average latency of the filter, how often it filters out a particular account, how often it leads to an empty set, etc.


# Going Forward #

Note that the filter from the previous section is rather simple and generally [things will get much more complicated](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/static_filters.cc#L52). Luckily, RTBKit provides a number of generic filters which can be composed to quickly create interesting filters. Here's a quick rundown of the various building blocks currently available:

* [`IncludeExcludeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L529)
* [`CreativeIncludeExcludeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L278)
* [`ListFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L412)
* [`CreativeListFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L221)
* [`RegexFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L323)
* [`CreativeRegexFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L127)
* [`IntervalFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L110)
* [`DomainFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L234)

While explaining these building blocks is out of scope for this tutorial, there are multiple examples in the existing RTBKit filters which can be found here:

* [static filters](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/static_filters.h)
* [creative filters](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/creative_filters.h)

Finally, testing is an important part of writing a filter and RTBKit also provides a number of [utilities](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/testing/utils.h) for testing your filters. Once again, explaining these utilities is out of scope for this tutorial but you can find several examples in the existing RTBKit tests:

* [static filters](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/testing/static_filters_test.cc)
* [creative filters](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/testing/creative_filters_test.cc)

# Filters as plugins #

Any custom filter can now be added to RTBkit as a plugin without changing its code base. An example on how to create a filter plugin is given at [filter plugin folder](https://github.com/rtbkit/rtbkit/tree/master/rtbkit/plugins/filter). In order to create a filter as a plugin, you need to create one (or multiple) file containing the filters. In the example given above, the file [custom_filter.h](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/filter/custom_filter.h) contains two filters ([MyFilter](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/filter/custom_filter.h#L29) and [YourFilter](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/filter/custom_filter.h#L62)). In order to dynamically load the filters, one needs to register the filters inside .cc file as [follows](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/filter/custom_filter.cc#L129-L140):
```c++
namespace {

struct AtInit {
    AtInit()
    {
        RTBKIT::FilterBase::registerFactory<RTBKIT::MyFilter>();
        RTBKIT::FilterBase::registerFactory<RTBKIT::YourFilter>();
    }

} AtInit;

} // namespace anonymous
```

Once this is done, the filter library should be built as a dynamic library (.so) and the library name should be `lib[filter-file-name].so` (see [filter.mk](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/filter/filter.mk)) 

Now left to tell to the router that we want to add extra filters to the filter pool. First we need to define a json [filter configuration file](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/filter/testing/test-filter-config.json). This file contains three fields:
* `extraFilterLibs` : A list that contains all custom filter files to be loaded dynamically
* `filter-activate` : A list of filter names that will be loaded to filter pool (if this field is empty or not present then all custom filters (contained by the libs given in extraFilterLibs) and all [default filters](https://github.com/rtbkit/rtbkit/tree/master/rtbkit/core/router/filters) will be applied). Note that this section may also contain the name of default filters, for example if you want to use only Segments filter and your custom filter. Make sure that the filter names given here exists either in a file given as extraFilterLibs or in static filters or in creative filters 
* `filter-deactivate` : A list of filter names that will be deleted from activated filter list. If left empty or not present, all activated filters will be used

Note: In general a filter configuration file contains either filter_activate or filter_deactivate field. You can use:
* `filter_activate`: if you want to use only few filters 
* `filter_deactivate`: if you want to exclude few filters

Now we have to tell the router that we want to use some custom filters. This is done by passing the the configuration file to the router-runner as a command line option [`filters-configuration`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/router_runner.cc#L117). If this option is not given, router only loads the default filters
