# Introduction

## Bidding Agent

In the context of RTBKit a bidding agent receives bid requests from the router and answers it with a bid response. The router then processes the bid and send it back to the exchange.

The usual way to implement a bid request is to do so in C++ using message queue to receive and send requests and responses. 

As described in [HttpBidderInterface](https://github.com/rtbkit/rtbkit/wiki/HttpBidderInterface) it is now also possible to receive and answer to bids through HTTP interface.

## HTTP API

The API used to exchange bids between the bidding agent and the router is that described on OpenRTB standard, which are build on top of HTTP protocol and relies on JSON messages to send requests and responses between the router and the bidding agent.

The bidding agent must provide an http service that will be queried by the router over TCP, using an HTTP POST, containing a JSON openRTB request message in its body. The bidding agent must them serve an HTTP response with a JSON openRTB response in the body of the message.

For further details about this workflow please refer to [openRTB](http://openrtb.github.io/OpenRTB/) standard.


# Implementation

Here we will discuss the implementation details of the implementation in python. A example implementation can be found at RTBKit examples folder (check rtbkit/examples/httpapi/htt_bid_agent_ex.py)

## Framework

Python does provide a basic http sever abstraction (BaseHTTPServer, BaseHTTPRequestHandler), but during our tests we found out that this basic implementation is not robust enough and does not scale well with larger loads. In tests we were not able to serve more than a few dozens queries per second.

Therefore it is recommended that for production purposes a scalable solution should be used. There are several web frameworks available in python that might expedite development and at the same time provide a robust solution. Just to cite a few: TornadoWeb, Pyramid, Flask, Bottle, CherryPy, WebPy...

The example implementation provided on RTBKit examples folder uses TornadoWeb.

## Handling HTTP Requests

## Processing OpenRTB messages

## Ad Server Events

## Budget Pacing 

# Deploying

## Stack Bootstrap

## Agent Configuration

## Banker Account Creation

