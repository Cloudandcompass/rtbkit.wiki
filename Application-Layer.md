RTBKIT ships with two components that can talk to the MasterBanker:

* the **SlaveBanker**, an object that implemennts the **Banker** interface and acts as a slave of the master banker.
* the **SlaveBudgetController** that simply acts as a proxy to the master banker.

The MasterBanker itself provides a REST API that can be used to manipulate the accounts tree and the budget associated with a given account. The class that is used to expose the REST API is the [RestServiceEndpoint](https://github.com/rtbkit/rtbkit/blob/master/soa/service/rest_service_endpoint.h#L69) class. The interesting part about this class is that it exposes two endpoints to access the underlying REST API:

* ZeroMQ ;
* HTTP.

This means that the MasterBanker API can be accessed through a standard HTTP client, for example a browser, or a zeromq connection. One thing about the zeromq connection is that it needs ZooKeeper to be properly discovered, whereas the http endpoint can be accessed with a standard well-known URI.


Knowing that, it is possible to configure the SlaveBanker and SlaveBudgetController objects to talk to the MasterBanker through either HTTP or ZeroMQ. This abstraction layer is represented by the [https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/banker/application_layer.h#L29](ApplicationLayer) interface. RTBKIT ships with two concrete implementations of this interface:

* [HttpLayer](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/banker/application_layer.h#L85) that uses the **http** endpoint ;
* [ZmqLayer](https://github.com/rtbkit/rtbkit/blob/master/rtbkit/core/banker/application_layer.h#L138) that uses the **zeromq* endpoint.

By default, the ZmqLayer will be used. The ZmqLayer will use ZooKeeper to discover the MasterBanker zeromq endpoint. The HttpLayer, however, only needs the  URI of the MasterBanker.

To configure the SlaveBanker or SlaveBudgetController to use a specific ApplicationLayer, we just need to create a new application layer and call setApplicationLayer on the object, like so:

```cpp
SlaveBudgetController budgetController;

auto layer = make_application_layer<HttpLayer>("http://master-banker-host:port");
budgetController.setApplicationLayer(layer);
```
