This page will help you to integrate your  RTBKIT with rubicon exchange for testing mode.The open rtb version of RTBKIT is 2.1 .While  rubicon get migrated to open rtb 2.2.

1) Change the open rtb version to 2.2 in 
    rtbkit/plugins/exchange/openrtb_exchange_connector.cc .
> 
>    if (openRtbVersion != "2.2") {
>         connection.sendErrorResponse("UNSUPPORTED_OPENRTB_VERSION", "The request is required to be using > version 2.2 of the OpenRTB protocol but requested " + openRtbVersion);
>         return none;
>     }

2) Change Exchange type to rubicon in
   rtbkit/examples/router-config.json

> "exchangeType": "rubicon",
>  "listenPort": 10002,

3) For testing integration with Rubicon.Use this url

>http://integration.rubiconproject.com/rtb/request

4) Here we have RTB Endpoint.Make sure the IP of your linux box on which RTB is configured should be open for request on port 10002.So your RTB End Point will look like this.

>RTB Endpoint: http://111.111.111.111:10002/auctions

5) Now create Rubicon based Bidding agent.We are using node.js for it.

a) Download bidding agent node based for rubicon from here.
>https://github.com/mayankit/rtbkit/tree/master/rtbkit/plugins/bidding_agent/rubicon_bidding_agents/nod_300_250

b) Here we have all the configuration in **agent-config.json**.This particular bidding agent is created for 300 x 250 addvertisement.You are free to modift it accordingly.

d) Run command node <path of bidding agent>/node_300_250/nodebidagent.js 

6) Now send request from rubicon integration page.After sending some request it will get passed for some cases.



   
