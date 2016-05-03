##Table of Contents

* [[What is RTBkit?]]
* [[Roadmap]]

###Developer Documentation
* [[Getting Started]]
* [[RTBkit Deps and Ubuntu 14.04]]
* [[Pull Request Guidelines]]
* [[Coding Standards]]
* [[Demo Stack]]
    * [[How to scale the demo stack]]
    * :cloud: [[How to launch the demo stack with the AWS CloudFormation Template]] 
* [[How to compile static filters test]]
* [[RTBkit Binary Package]] 

###System Description
* [[Architecture]]
* [[Bid Request Lifecycle]]
* [[ZooKeeper Nodes]]
* [[Load Shedding]]
* [[Banker]]
    * [[Accounts]]
    * [[Cash flow steps]]
    * [[REST API|Banker-JSON-API]]
    * [[Banker Database|Banker-Database]]
    * [[Pacing]]
    * [[Application layer]]
* [[Post Auction Loop State Machine]]
* [[Post-Auction Loop Sharding]]
* [[ZMQ Endpoints]]

###:electric_plug: Plugins
* [[Analytics Plugin]]
* [[Exchange connector]]
    * [[Overview of Developing an Exchange Connector]]
    * [[How to configure an Exchange Connector]]
    * [[Exchange specific configuration]]
    * [[Exchange Connectors]]
* [[How to write a win cost model]]
* [[Ad server connector]]
    * [[Standard Ad Server Protocol]]
* [[Bidder Interface]]
    * [[HttpBidderInterface]]
    * [[Multi bidder Interface]]
* [[Bidding agent]]
    * [[NodeJS Bidding Agents]]
    * [[Agent Configuration and Filtering]]
    * [[How to write a bidding agent using Python and HTTP API]]
* [[Augmentor]]
* [[Data logger]]
* [[Filter]] :repeat: 
* [[Bid request pipeline]] :new: 
* [[Extension]] :new: 
* [[Expanders]] :soon:

###:wrench: Tools and Scripts
* [[Description]]
* [[Integration Endpoints]]
* :chart_with_upwards_trend: [[Monitoring using graphite]] 
    * [[Graphite Keys]]
    * [[Troubleshooting RTBkit Using Graphite]]
    * [[How to Set Up Federated Graphite]]
* [[Monitoring Using tmux]]
* [[Agent Gateway]]
* [[Data Sync]]
* [[RTBKit Quickboard]]
* [[Ansible Playbook]] 
