This page lists the exchange connectors that are currently available with the RTBKit distribution. Its goal is also to help RTBKit users to coordinate their efforts by registering their interest in a particular exchange. 

Please **add your email to the Community Interest** column if you're interested by a specific connector. We'll notify you when it's made available. 

If you are actually developing a connector for a particular exchange, **please update this table with the appropriate information**. 

For any questions or difficulty updating this page, please contact info@rtbkit.org

<table>
<tr><th>Exchange</th><th>Status*</th><th>Community Interest</th><th>Id</th></tr>
<tr><td>Generic OpenRTB</td><td>Available</td><td></td><td>openrtb</td></tr>
<tr><td>Rubicon</td><td>Available(4)</td><td></td><td>rubicon</td></tr>
<tr><td>GumGum</td><td>Available<(3)/td><td></td><td>gumgum</td></tr>
<tr><td>Mopub</td><td>Available(3)</td><td></td><td>mopub</td></tr>
<tr><td>Google AdX</td><td>Available(4)</td><td></td><td>adx</td></tr>
<tr><td>BidSwitch</td><td>Available(3) - Contact matt@iponweb.net for interest</td><td></td><td>bidswitch</td></tr>
<tr><td>AppNexus</td><td>Available(3) </td><td></td><td>appnexus</td></tr><tr><td>Rightmedia</td><td>In development by gabriel.bursztyn@usmediaconsulting.com </td><td></td><td>rmx</td></tr>
<tr><td>Nexage</td><td>Available(4)</td><td></td><td>nexage</td></tr>
<tr><td>Adap.tv</td><td>In development</td><td>1</td><td></td></tr>
<tr><td>Zenovia Digital Exchange</td><td>In development by dringdahl@zenoviaexchange.com</td><td>   </td><td></td></tr>
<tr><td>Facebook</td><td> Available(2)</td><td></td><td>fbx</td></tr>
<tr><td>Smaato</td><td>Available(2)</td><td></td><td>smaato</td></tr>
<tr><td>Casale</td><td>Available(2)</td><td></td><td>casale</td></tr>
<tr><td>Pubmatic</td><td>In demand</td><td>7</td><td></td></tr>
<tr><td>E-planning</td><td>In development by ---@e-planning.net</td><td>1</td><td></td></tr>
<tr><td>OpenX</td><td>In demand</td><td>14</td><td></td></tr>
<tr><td>AOL Marketplace</td><td>In demand</td><td>5</td><td></td></tr>
<tr><td>adap.tv</td><td>In demand</td><td>4</td><td></td></tr>
<tr><td>BRX</td><td>In demand</td><td>3</td><td></td></tr>
<tr><td>SpotXchange</td><td>In demand</td><td>4</td><td></td></tr>
<tr><td>ANTS.vn</td><td>In demand</td><td>1</td><td></td></tr>


</table>

##*Status
We use the following grading system for the level of support for various exchanges

1. Built to specification - the exchange connector has been built to the specification provided by the exchange
1. Bid requests parsed - the exchange connector has been tested with bid request samples provided by the exchange
1. Response tested - the exchange connector has been tested to send a response back to an exchange
1. In production - the exchange connector has been tested and deployed in a production environment

#Naming

Note that the exchange connector identifier (Id) is used by the router to locate the library and load it when needed. Thus, it needs to follow this pattern:

```
"lib" + id + "_exchange.so".
```

For example, the OpenRTB exchange connector lives in `libopenrtb_exchange.so`.