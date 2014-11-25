# Introduction

### Bidding Agent

In the context of RTBKit a bidding agent receives bid requests from the router and answers it with a bid response. The router then processes the bid and send it back to the exchange.

The usual way to implement a bid request is to do so in C++ using message queue to receive and send requests and responses. 

As described in [HttpBidderInterface](https://github.com/rtbkit/rtbkit/wiki/HttpBidderInterface) it is now also possible to receive and answer to bids through HTTP interface.

### HTTP API

The API used to exchange bids between the bidding agent and the router is that described on OpenRTB standard, which are build on top of HTTP protocol and relies on JSON messages to send requests and responses between the router and the bidding agent.

The bidding agent has to provide an HTTP service that will be queried by the router over TCP, using an HTTP POST method. The query must contain a JSON OpenRTB request message in its body. The bidding agent must them serve an HTTP response with a JSON OpenRTB response in the body of the message.

For further details about this workflow please refer to [OpenRTB](http://openrtb.github.io/OpenRTB/) standard.


# Implementation

Here we will discuss the implementation details of the implementation of a bidding agent in python. A example implementation can be found at RTBKit examples folder (rtbkit/examples/httpapi/http_bid_agent_ex.py)

### Framework

Python does provide a basic http sever abstraction (BaseHTTPServer, BaseHTTPRequestHandler), but during tests it was found that this basic implementation is not robust enough and does not scale well with larger loads. In the tests it was not able to serve more than a few dozens queries per second.

Therefore it is recommended that for real application purposes a scalable solution be used. There are several web frameworks available in python that can both expedite development and at the same time provide a robust solution. Just to cite a few: TornadoWeb, Pyramid, Flask, Bottle, CherryPy, WebPy...

The example implementation provided on RTBKit examples folder uses TornadoWeb.

The workflow of the bidding agent can be understood as:
```
router -> 
   (HTTP / POST : OpenRTB / Request) -> 
      BiddingAgent : { HttpServer -> Process OpenRTB JSON -> 
         (HTTP / HEADER 200 : OpenRTB / Response) } -> 
            router
```

Simultaneously the bidding agent can listen to answers (win/loss) event:
```
(win-event) -> BiddingAgent
```

And lastly, the bidding agent needs to send requests to the banker to top up the campaign budget. In such a way as to pace the budget expenditure while allowing the payment of the bids submitted.
```
BiddingAgent -> (HTTP:REST request/JSON) -> Banker
``` 

The details of the implementation of such flow are described in the following paragraphs. All code shown are from the python bidding agent example from RTBKit, but it can be extrapolated to use any other python frameworks.

### Handling HTTP Requests

### Processing OpenRTB messages

### Ad Server Events

### Budget Pacing 

# Deploying

### Stack Bootstrap

### Agent Configuration

### Banker Account Creation

