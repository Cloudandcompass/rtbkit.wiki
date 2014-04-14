In this wiki we'll give a brief introduction on how to write a new static filter for RTBKit.


# Introduction #

Static filtering in RTBKit has two goals: 1) determine which agent is interested in a bid request and 2) determine which creatives can be used to a given impression. RTBKit provides a framework that is capable of deriving 1) while calculating 2).

Since filtering is executed on thousands of bid requests per second, it needs to fast and scale as the number of agent configuration grows. To achieve this, allows filters to preprocess configs to build efficient look up tables that uses bitfields to quickly compose and manipulate sets of configurations and their creatives.

Before you start writting a static filter you first need to determine if it's the right construct for your use case. Generally, if all the information you need to filter a bid request is in the bid request and the agent configuration then, yes, you should go ahead and write a new filter. Otherwise, you're better off writting an [augmentor]() and using the dynamic filter instead.


# Config Filter VS Creative Filter #

First step to building a filter is to determine whether you'll be filtering on creatives or on configs. While both types resides on the same basic framwork, creative filters have specialized utilities aimed at reducing the boiler-plate code to get up and running. If your filter requires information specific to creatives or impressions (format, position on the page, etc.) then you want a creative filter which should derive from the [`CreativeFilter`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_creative_filters.h#L26) class. Otherwise you should derive your filter from the [`FilterBaseT`](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/generic_filters.h#L24) class. Both these classes uses the [curiously recurring template pattern](http://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) which means that your class should be provided as the template parameter like so:

```c++
struct MyFilter : public FilterBaseT<MyFilter>
{
	static constexpr const char* name = MyFilter;
    unsigned priority() const { return 10; }
	// ...
};
```

You'll also need to provide a name which will be used to record metrics in graphite and a priority which will be used to determine in which orders the filters will be executed. The filters are sorted by priorities in ascending order where the smallest priority is executed first. Note that the RTBKit filters have [preset priorities](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/router/filters/priority.h).


# Basic Iterative Filter #

Since building filters using lookup tables and preprocessing can be become pretty complicated, it's recommended that you start off with a simple iterative filter instead. An iterative filter is a filter that derives from either the [`IterativeFilter`]() class or the [`CreativeIterativeFilter`]() class and provides a simple interface whereby the filter function can return a simple true or false result. You can find an example below:

```c++
struct MyIterativeFilter : public IterativeFilter<MyIterativeFilter>
{
	static constexpr const char* name = MyFilter;
    unsigned priority() const { return 10; }
	bool filterConfig(FilterState& state, const AgentConfig& config) const
	{
		return state.request.ext["id"].asInt() == config.externalId;
	}
};
```

This filter simply states a config is interested in a bid requests only if the bid request has it's external id in its `ext.id` field. Creating an iterative creative filter is generally the same but you'll need to derive from the [`filterCreative`]() function instead.

For RTBKit to know about your filter, you'll need to register with the [`FilterRegistry`]() in a cpp file like so:

```c++
namespace {
struct InitFilters
{
    InitFilters()
    {
        RTBKIT::FilterRegistry::registerFilter<MyIterativeFilter>();
    }
} initFilters;
} // namespace anonymous
```

As you can see, iterative filters are pretty easy to create. The downside is that it needs to iterate over every configuration and creative combination which means that it doesn't scale too well when dealing with hundreds of agent configuration. It's usually best to start with a simple iterative filter and move on to an optimized filter if it's not keeping up.

# ConfigSet and CreativeMatrix #
