With the `HTTPBidderInterface` RTBkit has introduced a new abstraction to give more freedom in the implementation of the bidding logic. This effor is still ongoing but the main pieces are in place. 

In the past, the router class was essentially processing the auction, sending bid requests to selected agents subscribed to it and processing their response. Now, the router defers most of the management to a bidder interface plug-in. The router still has list of subscribers, and still filters the bid request and performs the augmentation. Then, it requests a single bid response from the bidder interface given a list of potential bidders for the bid request. Thus, the notion of subscriber persists (and is still called an agent configuration) but the notion of having a Bidding Agent process connected to the router (and the post auction loop) is not an assumption anymore.

Both are using a bidder interface plug-in that:

1. provides a list of subscribers
2. returns a bid response from a bid request and a list of potential bidders
3. accepts win/loss and campaign events

## Configuration

There are currently two implementations of the bidder interface in RTBkit. By default, the `AgentBidderInterface` is instantiated and behaves as usual. In cases where you want to forward the work to an external component, the `HttpBidderInterface` was introduced. 

To configure it, it needs to be added to the router and the post auction loop. Both components take a new parameter `--bidder=<filename>` where the `filename` is the configuration file for the bidder interface. There is an example in `rtbkit/examples/bidder-config.json` that is used by default if no configuration file is specified.

Here is an example of the json object that configures the HttpBidderInterface:
```json
{
    "type": "http",
    "router": {
        "host": "http://downstream-host:8950",
        "path": "/auctions"
    },
    "adserver": {
          "host": "http://downstream-host",
          "winPort": 18143,
          "eventPort": 18144
    }
}
```

`router` describes the endpoint to which bid requests will be forwarded by the interface. `adserver` describes the endpoint to which wins and campaign events will be forwarded. The `router` configuration part is used by the router whereas the `adserver` part is used by the PostAuctionLoop.

## Validation

For the `HttpBidderInterface` to work, the agent configuration must be added to the agent configuration service using the proper REST calls. It must contain an account name, the proper filters and an external id. Budget also needs to be allocated for this account using the proper banker REST calls. When the configuration is not needed anymore, it can be removed from the AgentConfigurationService by using an HTTP DELETE call on the given route: `/v1/<agentName>/config`.

**Note:** this is the responsibility of the user to handle the lifetime of the configurations that are manually pushed to the ACS through the REST calls.

The HttpBidderInterface will send an OpenRTB bid request augmented with a list of allowed ids for each impression. This list of ids is the list made from the external id of each agent configuration that passed the filtering process for this bid request and is put as an `ext` field in the BidRequest impression, called `external-ids` . The expected answer to the HTTP request is either 200 with a valid OpenRTB bid response object or a 204, meaning there is no bid. Any other return status will be treated as an error.

Here is a complete example bid request with the field set ...

```json
    {
      "wseat": [
        "43"
      ],
      "user": {
        "id": "ABCD1234"
      },
      "at": 2,
      "bcat": [
        "IAB26",
        "IAB25",
        "IAB25-3"
      ],
      "cur": [
        "USD"
      ],
      "device": {
        "ua": "USER_AGENT_STRING",
        "language": "en",
        "ip": "0.0.0.0",
        "geo": {
          "zip": "00000",
          "region": "STATE",
          "country": "COUNTRY",
          "city": "City"
        }
      },
      "id": "ABCD1234",
      "imp": [
        {
          "id": 1,
          "ext": {
            "external-ids": [
              5
            ]
          },
          "banner": {
            "w": 300,
            "topframe": 0,
            "pos": 0,
            "h": 250
          }
        }
      ],
      "site": {
        "publisher": {
          "id": "openx_"
        },
        "page": "URL",
        "id": "ID",
        "domain": "www.somesite.com",
        "cat": [
          "IAB2",
          "IAB2-1"
        ]
      }
    }
```
    