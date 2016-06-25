# Introduction

### Bidding Agent

In the context of RTBKit a bidding agent receives bid requests from the router and answers it with a bid response. The router then processes the bid and send it back to the exchange.

The usual way to implement a bid request is to do so in C++ using ZMQ to receive and send requests and responses. 

As described in the [HttpBidderInterface](https://github.com/rtbkit/rtbkit/wiki/HttpBidderInterface) wiki, it is now also possible to receive and answer to bids through HTTP interface.

### HTTP API

The API used to exchange bids between the bidding agent and the router is that described on OpenRTB standard, which are build on top of the HTTP protocol and relies on JSON messages to send requests and responses between the router and the bidding agent.

The bidding agent has to provide an HTTP service that will be queried by the router over TCP, using an HTTP POST method. The query must contain a JSON OpenRTB request message in its body. The bidding agent must then serve an HTTP response with a JSON OpenRTB response in the body of the message.

For further details about this workflow please refer to [OpenRTB](http://openrtb.github.io/OpenRTB/) standard.


# Implementation

Here we will discuss the implementation details of the implementation of a bidding agent in python. An example implementation can be found in the examples folder (rtbkit/examples/httpapi/http_bid_agent_ex.py)

### Framework

Python does provide a basic HTTP sever abstraction (BaseHTTPServer, BaseHTTPRequestHandler), but during our tests we found that this basic implementation is not robust enough and does not scale well with larger loads. We were unable to serve more than a few dozens queries per second.

Therefore it is recommended that for real applications, a scalable solution should be used. There are several web frameworks available in python that can both expedite development and at the same time provide a robust solutions. Just to cite a few: TornadoWeb, Pyramid, Flask, Bottle, CherryPy, WebPy...

The example implementation provided on RTBKit examples folder uses TornadoWeb.

The workflow of the bidding agent can be understood as:
```
router -> 
   (HTTP / POST : OpenRTB / Request) -> 
      BiddingAgent : { HttpServer -> Process OpenRTB JSON -> 
         (HTTP / HEADER 200 : OpenRTB / Response) } -> 
            router
```

Simultaneously the bidding agent can listen to auction results (eg. win, loss, etc.):
```
(win-event) -> BiddingAgent
```

And lastly, the bidding agent needs to send requests to the banker to top up the campaign budget to allow the bidding agent to bid. Ideally this is done is small chunks to evenly distribute the campaign budget over the lifespan of the campaign.
```
BiddingAgent -> (HTTP:REST request/JSON) -> Banker
``` 

The implementation details for the bid request flow are described in the following paragraphs. All code shown are from the python bidding agent example and can be extrapolated to use any other python frameworks.

### Handling HTTP Requests

To implement the HTTP API for bid requests, the bidding agent must implement an specialized web server. Luckily this is currently a very common application, and almost every language has some kind of HTTP Server abstraction either in the language core or as a library or framework. As previously stated this article discuss an example implementation in python/Tornado.

The bidding agent will be listening on an arbitrary TCP port and will receive HTTP POST requests with a JSON message on the request body that specifies a bid request.

Upon receiving this request the agent must dispatch the request to a request handler that asynchronously should process the request and prepare the answer that will be send back to the router.

In python using tornado, we simply implement a dispatch handler and add it to an web application that is attached to a HTTP server.

So lets take a look at each one of these parts. That is only one possible solution used as example.

These are the classes implementing the request handlers
```python

class TornadoBaseBidAgentRequestHandler(RequestHandler):
    def post(self):
        result_body = self.process_req()
        self.write(result_body)

    def get(self):
        result_body = self.process_req()
        self.write(result_body)

    def process_req(self):
        ...
        if self.request.headers["Content-Type"].startswith("application/json"):
            req = json.loads(self.request.body)
        else:
            req = None

        if (req is not None):
            resp = self.process_bid(req)
        ...

        return resp


    def process_bid(self, req):
        ...

class TornadoFixPriceBidAgentRequestHandler(TornadoBaseBidAgentRequestHandler,
                                            FixedPriceBidderMixIn):
    def __init__(self, application, request, **kwargs):
        super(TornadoBaseBidAgentRequestHandler, self).__init__(application, request, **kwargs)
        if (self.bid_config is None):
            self.do_config()

    def process_bid(self, req):
        resp = self.do_bid(req)
        return resp


```

The class `FixedPriceBidderMixIn` used as mixin by `TornadoFixPriceBidAgentRequestHandler` is a strategy class that actually contains the bid logic and decides how much one bid request is worth paying for. In the case of the example it is a fixed price bidding, which pays the same value for every and all bid request. It has to implements just 2 methods `do_bid()` and `do_config`:

```python
class FixedPriceBidderMixIn():
    def do_config(self):
        ...

    def do_bid(self, req):
        ...

``` 

Then finally the web application is created with this request handler and attached to the web server.

```python

def tornado_bidder_run():
    # bind tcp port to launch processes on requests
    sockets = netutil.bind_sockets(bid_port)

    # Tornado app implementation
    app = Application([url(r"/", TornadoFixPriceBidAgentRequestHandler)])

    # start http servers and attach the web app to it
    server = httpserver.HTTPServer(app)
    server.add_sockets(sockets)

    # main io loop. it will loop waiting for requests
    IOLoop.instance().start()

```

So there it is. The HTTP server socket will listen to the specified port and dispatch every request to an instance of `TornadoFixPriceBidAgentRequestHandler`, which will process each request and generate a response.

### Processing OpenRTB messages

The request handler receives JSON messages according to OpenRTB standard.

So a simple class called `OpenRtb_response` was implemented, which deals with these request messages and process then into partially empty standard responses that are further processed by `FixedPriceBidderMixIn` to compose the final response to the bid.

```python

class OpenRtb_response():
    # template obejcts
    bid_object = {key_id: "1",
                  key_impid: "1",
                  key_price: 1.0,
                  key_crid: "",
                  key_ext: {key_priority: 1.0}}
    seat_bid_object = {key_bid: [deepcopy(bid_object)]}
    bid_response_object = {key_id: "1",
                           key_seatbid: [deepcopy(seat_bid_object)]}

    def get_empty_response(self):
        ...

    def get_default_response(self, req):
        ...


class FixedPriceBidderMixIn():
    openRtb = OpenRtb_response()

    def do_config(self):
        ...

    def do_bid(self, req):
        # assemble defaul response
        resp = self.openRtb.get_default_response(req)

        # update bid with price and creatives
        crndx = 0
        ref2seatbid0 = resp[OpenRtb_response.key_seatbid][0]
        for bid in ref2seatbid0[OpenRtb_response.key_bid]:
            ...

        return resp

```

Then after the message is processed, the response is returned to the HTTP request handler which sends it back to the router.

### Budget Pacing 

The bidding agent needs budget to bid, but the account for the campaign has to be paced to distribute the budget expenditure over time.

To do so the agent has to pace the budget by toping up its account from the bank periodically. This is accomplished by making REST requests to the banker from time to time. The REST API to the banker is described in the wiki at [Banker JSON API](https://github.com/rtbkit/rtbkit/wiki/Banker-JSON-API).

In the bidding agent, it's only necessary to add a call to the proper banker REST API every few minutes. So a simple pacer class was implemented:

```python
class BudgetPacer(object):
    def config(self, banker_address, amount, account):
        self.body = '{"USD/1M": '+str(amount)+'}'
        self.headers = {"Accept": "application/json"}
        self.url = "http://" + banker_address[0]
        self.url = self.url + ":" + str(banker_address[1])
        self.url = self.url + "/v1/accounts/"+account+"/balance"
        self.http_client = AsyncHTTPClient()

    def http_request(self):
        print("pacing budget!")
        try:
            self.http_client.fetch(self.url, 
                                   callback=handle_async_request, 
                                   method='POST',
                                   headers=self.headers,
                                   body=self.body)
        except:
            print("pacing - Failed!")

```

Notice that an asynchronous HTTP client is being used for this request to avoid blocking the bidding agent service waiting for the banker's response.

The pacer is called every few minutes by the main IO loop of the server

```python
def tornado_bidder_run():
    ...
    # start budget pacer
    pacer = BudgetPacer()
    pacer.config((banker_ip, banker_port), budget, account)
    # add periodic event to call pacer
    PeriodicCallback(pacer.http_request, period).start()
    ...
```

### Ad Server Events

Since this is a minimalist bidding agent that does not have any inherent intelligence, the ad server events are just being received and acknowledged, but no further action is taken on them.

So we just need to add two extra HTTP servers to listen to the specified ad server ports and answer HTTP 200 to every message.

```python
class TornadoDummyRequestHandler(RequestHandler):
    def post(self):
        self.set_status(200)
        self.write("")

    def get(self):
        self.set_status(200)
        self.write("")

...

def tornado_bidder_run():
    ...
    adserver_win = Application([url(r"/", TornadoDummyRequestHandler)])
    adserver_win.listen(win_port)
    adserver_evt = Application([url(r"/", TornadoDummyRequestHandler)])
    adserver_evt.listen(evt_port)
    ...
```


# Deploying

### Stack Bootstrap

To have the HTTP Bidding Agent working on the RTBKit Stack it is necessary to configure the stack to send bid requests to the agent via HTTP request.

The [HTTPBiderInterface](https://github.com/rtbkit/rtbkit/wiki/HttpBidderInterface#configuration) wiki page describe this process in detail.

The RTBKit has a sample JSON config file to facilitate this process: sample.http_bidder-config.json
```json
{
    "type": "http",
    "router": {
        "host": "http://localhost:7654",
        "path": "/"
    },
    "adserver": {
          "host": "http://localhost",
          "winPort": 7653,
          "eventPort": 7652
    }
}
```


### Banker Account Funding

It is also necessary to fund the bidding agent account. For details on how to do that check the [Demo Stack](https://github.com/rtbkit/rtbkit/wiki/Demo-Stack#rtbkit) wiki page.


### Agent Configuration

And finally after the HTTP bidding is running one has to set its configuration in the Agent Configuration Server. A REST call to the Agent Configuration Server might look like:
```shell
curl -H "Accept: application/json" -X POST -d @http_config.json http://127.0.0.1:9986/v1/agents/my_http_config/config
```

Where `http_config.json` is for example:
```json
{
   "account": ["hello", "world"],
   "externalId": 123,
   "bidderInterface": "iface.http",
   "bidProbability": 0.5,
   "creatives": [
       {
           "id": 1,
           "width": 300,
           "height": 250
       }
    ]
}
```
