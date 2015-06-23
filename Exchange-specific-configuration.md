When configuring agents in RTBKit, some exchanges require some specific configuration. This configuration **MUST** be put in the `providerConfig` field of the agent and the creative. If the configuration is not correct or incomplete, RTBKit will then reject the configuration for the Exchange and will declare it as "incompatible". This section describes the complete configuration that are needed by the exchanges available in RTBKit. Every section is broken down in two sub-sections:

* Agent describes the configuration that must be filled in the `providerConfig` field of the `AgentConfig`
* Creative describes the configuration that must be filled in the `providerConfig` field of the Creative

## AdX

Here is the configuration needed by the [Adx Exchange Connector](http://www.google.com/intl/en/doubleclick/)

### Agent

No specific configuration required

### Creative

| Field                  | Type             | Description                                                              | Required |
| ---------------------- | ---------------- | ------------------------------------------------------------------------ | -------- |
| externalId             | string           | A unique identifier chosen by you for the creative in this response      | No       |
| htmlTemplate           | string           | The HTML snippet that will be placed on the web page to display the ad   | No       |
| clickThroughUrl        | string           | The destination URL for the creative                                     | No       |
| agencyId               | integer          | The Agency associated with this ad                                       | No       |
| vendorType             | array of integer | The allowed vendor types                                                 | No       |
| attribute              | array or integer | The attribute ids for the ads that can show this slot                    | No       |
| sensitiveCategory      | array of integer | The sensitive ad categories                                              | No       |
| adGroupId              | integer          | Id of the adgroup to attribute this impression to                        | No       |

## BidSwitch

Here is the configuration needed by the [BidSwitch Exchange Connector](http://www.iponweb.com/bidswitch/what-is-it/)

### Agent

| Field            | Type      | Description                                                   | Required |
| ---------------- | --------- | ------------------------------------------------------------- | ------- |
| iurl             | string    | Sample image URL (without cache busting) for content checking | Yes
| seat             | string    | ID of the bidder seat on whose behalf this bid is made        | Yes

**Example**

```json
"providerConfig" : 
{
     "bidswitch" : 
      {
          "iurl" : "http://www.gnu.org",
          "seat": "12345"
      }
}
```

### Creative

| Field            | Type            | Description                                                              | Required |
| ---------------- | --------------  | ------------------------------------------------------------------------ | -------- |
| nurl             | string          | Win notice URL. The url should contain ${AUCTION_PRICE} macro            | Yes      |
| adid             | string          | ID that references the ad to be served if the bid wins                   | Yes      |
| adomain          | array of string | Advertiser’s primary or top-level domain for advertiser checking         | Yes      |
| adm              | string          | Creative markup for banner ads                                           | No       |
| advertiser_name  | string          | The name of the advertiser serving the creative                          | No       |
| agency_name      | string          | The name of the agency representing the advertiser                       | No       |
| lpdomain         | array of string | The actual landing page domain of the creative if different from adomain | No       |
| language         | string          | Alpha-2/ISO 639-1 code of creative language                              | No       |                            
| vast_url         | string          | The url pointing to the location the VAST document for the bid response  | No       |
| duration         | integer         | Video ad duration in seconds                                             | No       |
| google           | object          | Contains additional information for Google bids                          | No       |
| yieldone         | object          | Contains additional information for YieldOne bids                        | No       |

*Google Object*

| Field            | Type             | Description                                                              | Required |
| ---------------- | ---------------  | ------------------------------------------------------------------------ | -------- |
| attribute        | array of integer | List of creative attributes as defined by Google                         | No       |
| vendor_ty0e      | array of integer | List of creative vendor types as defined by Google                       | No       |

*YieldOne Object*

| Field                | Type             | Description                                                              | Required |
| -------------------- | ---------------  | ------------------------------------------------------------------------ | -------- |
| creative_type        | string           | Creative type as defined by YieldOne                                     | Yes      |
| creative_category_id | integer          | Creative category as defined by YieldOne                                 | No       |

**Example**

```json
"providerConfig" : 
{
    "bidswitch" : 
    {
        "adid" : "BigBox",
        "adomain" : [ "rtbkit.org" ],
        "nurl" : "<img src=\"http://adserver-host/creative.png?width=300&height=250&price=${AUCTION_PRICE}&account=%{response.account}&brtimestamp=%{bidreque
st.timestamp}&brid=%{bidrequest.id}\"/>"
    }
}
```

## Casale

Here is the configuration needed by the [Casale Exchange Connector](http://www.indexexchange.com/)

### Agent

| Field                  | Type             | Description                                                              | Required |
| ---------------------- | ---------------- | ------------------------------------------------------------------------ | -------- |
| seat                   | integer          |  ID of the Casale exchange seat if DSP is used by multiple agencies      | Yes      |

### Creative

| Field                  | Type             | Description                                                                              | Required |
| ---------------------- | ---------------- | ---------------------------------------------------------------------------------------- | -------- |
| adm                    | string           | Code to render for ad. This value must include the notification macro                    | Yes      |
| adomain                | array of string  | Single-element array of the domain/landing page/brand to identify the advertiser (buyer) | Yes      |