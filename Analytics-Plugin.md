# Overview

We developed an Analytics plugin in line with the RTBkit 2.0 specification, which  we set up as an HTTP endpoint. One big advantage is that it is a dynamic tool where once it is configured and launched one can use the REST API to enable or disable different message channels. This can be very useful when you want to debug the flow of events for a short period of time. Another big part of this was to allow people to write data loggers in any language, by complying to the REST API. The analytics endpoint can be found in the plugins folder, whereas the analytics publisher is in the common folder and can be used to send messages to the analytics endpoint.

In the following sections we will show how to configure and use the current messages/channels, and how to add new messages/channels one may wish to use.

# Launching an Endpoint

Fist one needs to add the port and address of the analytics endpoint to the bootstrap.json.
The address is set with `"analytics-uri": "http://127.0.0.1:37495",` then under the portRanges you need to add the port using `"analytics": "37495",`.

Your bootstrap.json should then look like:
<pre>
    ...
    "zookeeper-uri": "localhost:2181",
    "analytics-uri": "http://127.0.0.1:37495",
    "portRanges": {
        "analytics":              37495,
        "logs":                   [16000, 17000],
        "router":                 [17000, 18000],
    ...
</pre>

Next to launch the endpoint you should add in the launch.json the analytics plugin. In the arguments to the plugin you can pass it some channel names that can be enabled on launch. An explanation of these channels will be given in the next section. Your launch.json should contain something similar to this:
<pre>
    ...
    {
        "name": "analytics",
        "root": ".",
        "path": "build/x86_64/bin/analytics_runner",
        "arg": [
            "-B", "rtbkit/sample.bootstrap.json",
            "--AUCTION",
            "--SUBMITTED",
            "--MATCHEDWIN",
            "--MATCHEDCLICK"
        ],
        "log": true
    }
    ...
</pre>

Finally you need to add the arguments to all the components that can send messages to the analytics endpoint, and those components are: router_runner, post_auction_runner, and adserver_runner. This means adding three arguments to each in the launch.json. The `"--analytics"` argument will enable sending the messages, whereas `"--analytics-connections"` followed by a number like `"12"` will determine the number of connections used to send these messages. Therefore in the launch.json the arg field for router, post-auction, and ad-server should look like:
<pre>
        ...
        "arg": [
            "-B", "rtbkit/sample.bootstrap.json",
            "--analytics",
            "--analytics-connections", "12"
        ],
        ...
</pre>

With this you now know how to launch an endpoint.

# Channels

In the analytics_runner.cc you may find some channels we have already included which will receive messages from the router, post_auction_service, and adserver. Notice they are all initially set to false and will be flipped to true based on the arguments provided in the launch.json. You may also use `--ALL` to simply enable all the channels.

<pre>
         ChannelFilter channels(
                 { {"AUCTION",       false},
                   {"ADSERVER_ERROR",false},
                   {"BID",           false},
                   {"CLICK",         false},
                   {"CONFIG",        false},
                   {"CONVERSION",    false},
                   {"ERROR",         false},
                   {"EXCHANGE_ERROR",false},
                   {"MATCHEDCLICK",  false},
                   {"MATCHEDLOSS",   false},
                   {"MATCHEDWIN",    false},
                   {"NOBUDGET",      false},
                   {"PAERROR",       false},
                   {"SUBMITTED",     false},
                   {"TOOLATE",       false},
                   {"UNMATCHEDWIN",  false},
                   {"UNMATCHEDLOSS", false},
                   {"UNMATCHEDCLICK",false},
                   {"USAGE",         false},
                   {"WIN",           false}
                 } );
</pre>

If you wish to add a new channel that you want to receive a message on, you simply need to add your channel name into this ChannelFilter and this will enable the endpoint to receive on that channel.

# REST API

Once everything is running one can simply use the REST API to dynamically enable and disable channels through the routes listed:

* **GET** 
  **/v1/channels**
  Returns a JSON object that lists channels and their state (enabled or disabled).

* **PUT,POST** 
  **/v1/enable?channel=CHANNEL_NAME**
  Will enable receiving on a certain channel.

* **PUT,POST**
  **/v1/disable?channel=CHANNEL_NAME**
  Will disable receiving on a certain channel.

* **PUT,POST**
  **/v1/enableAll**
  Will enable receiving on all channels.

* **PUT,POST** 
  **/v1/disableAll**
  Will disable receiving on all channels.

* **PUT,POST**
  **/v1/event**
  Will receive a JSON message containing a channel name and event.

* **GET**
  **/heartbeat**
  The analytics publisher will check every second through this route whether the analytics endpoint is alive or not.

In fact the analytics_publisher described above is a simple HTTP client that POSTs to the route /v1/event on the analytics endpoint. The post contains a json payload that is composed of a channel and an event which looks like: `{"channel": "A_CHANNEL_NAME", "event": "the message that is sent"}`.
