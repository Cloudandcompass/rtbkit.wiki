To extend the list of available creative macros and provide your own ones, RTBKit comes with a special [Expander](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/exchange/creative_expander.h) plugin.

This plugin provides two interesting classes that you can use to implement your own macros:

* [ExpanderBase](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/exchange/creative_expander.h#L13) can be used to add global macros
* [ExchangeExpander](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/plugins/exchange/creative_expander.h#L61) can be used to add macros to a specific exchange.

# ExpanderBase

To add your own global macros (available to all exchange connectors), you can use the `ExpanderBase` class and override the `registerExpanders` method:

```cpp
#include "rtbkit/plugins/exchange/creative_expander.h"

struct MyExpanders : public RTBKIT::ExpanderBase {
public:
    void registerExpanders(RTBKIT::CreativeConfiguration& config) {
        config.addExpanderVariable("bidrequest.site.page",
            [](const RTBKIT::CreativeConfiguration::Context& context) -> std::string {
                if (context.bidrequest.site) return context.bidrequest.site->page.toString();
                return "";
        });
    
    }
};
```

In the `registerExpanders` function, you should call the `addExpanderVariable` function that takes two parameters:
* The name of the macro (`bidrequest.site.page`)
* A callback of the form `std::string(const CreativeConfiguration::Context&)`. 

The `Context` is an object that contains all the information you should need when expanding your macro:
* The `BidRequest`
* The `Auction::Response`
* The `Creative`
* The `spotNum` (impression index)

Note that the callback should return an `std::string`, which is the actual value of the macro after expansion.

# ExchangeExpander

If you want macros to a specific exchange only, use the `ExchangeExpander` class. This class takes the exchange connector as a parameter. Then, override the `registerExchangeExpanders` function:

```cpp
struct RubiconExpanders : public RTBKIT::ExchangeExpander<RTBKIT::RubiconExchangeExpander> {
public:
    void registerExchangeExpanders(RTBKIT::CreativeConfiguration& configuration) {
        configuration.addExpanderVariable(...);
    }
};
```

# Plugin registration

To make your newly-created expander available to the plugin system, you finally have to register your plugin:

```cpp
namespace {

struct AtInit {
    AtInit()
    {
        RTBKIT::PluginInterface<RTBKIT::ExpanderBase>::registerPlugin("mycompany",
                []() { return new MyExpanders(); });
    }
} AtInit;

} // namespace anonymous
```

Now, the final step is to tell RTBKit to preload your library. To do that, it is recommended to use the `--preload` command-line argument. When launching the router, just pass it in your expander library:

```
router_runner --service-name "loc.node.router" --bootstrap configs/bootstrap.json ... --preload build/x86_64/bin/libmycompany_expander.so
```

RTBKit will then load your dynamic library and will register your custom expanders.