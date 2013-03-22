# Overview
The following page describes the architecture of RTBKit. The following diagram shows the components that are involved in the implementation of a fully-functional bidder. The core components are supplied by RTBKit whereas the others are either off-the-shelf components or must be implemented by users of RTBKit

![Architecture](images/rtbkit_architecture2.jpg)
# Core Components
This section provides a brief description of each of the RTBKit-supplied core components

## Router
This is the central component of the RTB stack. It performs the following functions:

* Receives bid requests from the various exchanges
* Filters them for the bidding agents
* Augments them with extra information (by calling the augmentors)
* Mediates between multiple bids
* Ensures real-time guarantees are met
* Guarantees we do not overspend

## Post-Auction Service

* Receives bids from the router that have been submitted to the exchange
* Receives notifications of wins, impressions, clicks and visits

## Master Banker
This is the component that manages budgets associated with campaigns

* Authorizes spend by given bidding agents
* Keeps track of budgets for each campaign
* Tallies up the spend for each campaign

# User-supplied Plugins
This section describes the components that users of RTBKit must supply in order to have a fully functional bidder.