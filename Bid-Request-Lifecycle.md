# Overview
The following page describes the lifecycle of a bid request as it flows through the various components of the system. 
![Architecture](images/rtbkit_architecture2.jpg)

1. The exchange sends a bid request to the router where it is parsed by the exchange connector
1. The router relays the bid request to the Augmenter
1. The augmenter returns augmentations("+") to the router
