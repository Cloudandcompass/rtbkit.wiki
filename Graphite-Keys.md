Most RTBkit components log real-time information and metrics in [Graphite](http://graphite.wikidot.com/). This has proven invaluable for monitoring the current state of the RTB stack.

This page gives some information about what those keys mean.

Note that keys for each component are prefixed by an installation name and a node name (given as command line parameters) when launching each component. For example, starting the router with an installation (e.g. **prod**) and a node name (e.g. on server **rtb1**) would give :

<code>prod.rtb1.router.bid</code>

Some keys are recorded by account and is signified in the following table using the accounts.* prefix.

# Keys

<table>
<tr><th>Graphite Key</th><th>Help</th></tr>
<tr><td>agents.*.AUCTION</td>
    <td>Number of bid requests received by the fixed-price-agent-ex
(post filters).</td></tr>
<tr><td>agents.*.bids</td>
    <td>The number of bids submitted by the agent.</td></tr>
<tr><td>agents.*.WIN</td>
    <td>The number of wins that have been received by the agent.</td></tr>
<tr><td>router.*.auctionsReceived</td>
    <td>Total number of bid requests received by the exchange connector
before load shedding.</td></tr>
<tr><td>router.accounts.*.bidResponseTimeMs</td>
    <td>Time (in milliseconds) taken by the agent to provide a bid response.</td></tr>
<tr><td>router.accounts.*.bids
    <td>Bid received from this agent.</td></tr>
<tr><td>router.accounts.*.droppedBids
    <td>Number of bids that expired after a request for bidding was sent but before a bid response was received.</td></tr>
<tr><td>router.accounts.*.filter.dynamic.augmentationTagsExcluded
    <td>Indication that the auction was filtered because it doesn't include any augmentation tag associated with this account.</td></tr>
<tr><td>router.accounts.*.filter.dynamic.notEnoughTime
    <td>Indication that the auction was filtered because the time left until the auction expires is not enough to process it.</td></tr>
<tr><td>router.accounts.*.filter.dynamic.tooManyInFlight
    <td>Indication that the auction was filtered because the number of bid request still not answered by the agent has reached its predefined maximum.</td></tr>
<tr><td>router.accounts.*.filter.dynamic.userBlacklisted
    <td>Indication that the auction was filtered because the user matches the black list.</td></tr>
<tr><td>router.accounts.*.filter.intoDynamicFilters
    <td>Indication that an auction enters the dynamic filtering stage of an agent.</td></tr>
<tr><td>router.accounts.*.filter.intoStaticFilters
    <td>Indication that an auction enters the static filtering stage of an agent.</td></tr>
<tr><td>router.accounts.*.filter.metric.timeElapsedBeforePreproMs
    <td>Time elapsed (in milliseconds) between the auction start and the preprocessing phase.</td></tr>
<tr><td>router.accounts.*.filter.metric.timeElapsedDuringPreproMs
    <td>Time elapsed (in milliseconds) during the preprocessing phase.</td></tr>
<tr><td>router.accounts.*.filter.metric.timeLeftBeforeDynamicFilter
    <td>Time (in milliseconds) available before the auction expired at the beginning of the dynamic filtering phase.</td></tr>
<tr><td>router.accounts.*.filter.metric.timeUsedBeforeDynamicFilter
    <td>Time elapsed (in milliseconds) between the auction start and the start of the dynamic filtering phase.</td></tr>
<tr><td>router.accounts.*.filter.metric.timeWindowMs
    <td>Time (in milliseconds) available for processing the auction before it expires.</td></tr>
<tr><td>router.accounts.*.filter.passedDynamicFilters
    <td>Indication that an auction passed all dynamic filters.</td></tr>
<tr><td>router.accounts.*.filter.passedStaticFilters
    <td>Indication that an auction passed all static filters.</td></tr>
<tr><td>router.accounts.*.filter.static.003_agentAppearsDead
    <td>Indication that the auction was filtered because the agent is not responsive.</td></tr>
<tr><td>router.accounts.*.filter.static.004_earlyTooManyInFlight
    <td>Indication that the auction was filtered because the number of bid request still not answered by the agent has reached its predefined maximum.</td></tr>
<tr><td>router.accounts.*.filter.static.005_notEnoughTime
    <td>Indication that the auction was filtered because the time left until the auction expires is not enough to process it.</td></tr>
<tr><td>router.accounts.*.filter.static.010_noSpots
    <td></td></tr>
<tr><td>router.accounts.*.filter.static.050_exchangeFiltered
    <td></td></tr>
<tr><td>router.accounts.*.filter.static.060_locationFiltered
    <td></td></tr>
<tr><td>router.accounts.*.filter.static.080_segmentExcluded_peer39
    <td></td></tr>
<tr><td>router.accounts.*.filter.static.080_segmentHasNoData_peer39
    <td></td></tr>
<tr><td>router.accounts.*.filter.static.080_segmentInfoMissing_tags
    <td></td></tr>
<tr><td>router.accounts.*.filter.static.085_hostFiltered
    <td></td></tr>
<tr><td>router.accounts.*.inFlight.averageAgeSeconds
    <td>Average age of all request for bid still not answered by the agent.</td></tr>
<tr><td>router.accounts.*.inFlight.numInFlight
    <td>Number of request for bid sent to the agent that were still not answered.</td></tr>
<tr><td>router.accounts.*.inFlight.oldestAgeSeconds
    <td>Age of the oldest request for bid send to an agent that was still not answered.</td></tr>
<tr><td>router.accounts.*.ping.incomingTimeMs
    <td>Time (in milliseconds) taken for the ping message to travel from the agent to the router.</td></tr>
<tr><td>router.accounts.*.ping.outgoingTimeMs
    <td>Time (in milliseconds) taken for the ping message to travel from the router to the agent.</td></tr>
<tr><td>router.accounts.*.ping.roundTripTimeMs
    <td>Time (in milliseconds) taken for the ping message to travel from the router to the agent and back to the router.</td></tr>
<tr><td>router.accounts.*.timeSinceHeartbeat
    <td>Time since we last received an heartbeat message from the agent. The agent will be considered dead after 5 seconds.</td></tr>
<tr><td>router.auctionDropped.noPotentialBidders
    <td>Auction is dropped since no bidders were selected during preprocessing.</td></tr>
<tr><td>router.auctionKeepPercentage
    <td>Chances that an auction received by the router will be processed. This value is constantly adjusted by monitoring the load on the router to avoid overloading it.</td></tr>
<tr><td>router.auctionPassedPreprocessing
    <td>Auction completed the preprocessing phase and bidders were selected for the augmentation phase.</td></tr>
<tr><td>router.bid
    <td>Bid received from an agent.</td></tr>
<tr><td>router.bidError.agentNotBidding
    <td>Bid response is not associated with a bid request.</td></tr>
<tr><td>router.bidError.agentSkippedAuction
    <td>Bid response is associated with an agent that wasn't selected to bid on this auction.</td></tr>
<tr><td>router.bidError.unknownAuction
    <td>Bid response is associated with an unknown auction.</td></tr>
<tr><td>router.exchange.*.requests
    <td>Auction processed.</td></tr>
<tr><td>router.exchange.*.spots
    <td>Number of spot for this auction.</td></tr>
<tr><td>router.numTimesCouldSleep
    <td>Number of times the router thread was able to process all its messages and go to sleep over the last 10 seconds.</td></tr>
<tr><td>PostAuctionLoop.processedWin
    <td>The total number of wins that have been received and processed by the post auction service.</td></tr>
<tr><td>router.preprocessAuctionTimeMs
    <td>Time (in milliseconds) taken to perform the preprocessing stage that filter auctions to find potential bidders and request bids.</td></tr>
<tr><td>router.routerDown
    <td>Router main thread is terminated.</td></tr>
<tr><td>router.routerLoop.asleep
    <td>Time (in milliseconds) the router thread was sleeping.</td></tr>
<tr><td>router.routerLoop.doConfig
    <td>Time (in milliseconds) taken to accept updates of bidder's configuration parameters.</td></tr>
<tr><td>router.routerLoop.doStartBidding
    <td>Time (in milliseconds) taken to filter auctions to find potential bidders and request bids.</td></tr>
<tr><td>router.routerLoop.doSubmitted
    <td>Time (in milliseconds) taken to process the auction and move it to the post auction loop after it was submitted to the exchange.</td></tr>
<tr><td>router.routerUp
    <td>Router main thread started.</td></tr>
<tr><td>router.tooLateAfterAugmenting
    <td>Auction expired after the augmentation phase but before being routed.</td></tr>
<tr><td>router.tooLateAfterRouting
    <td>Auction expired after being routed to agents.</td></tr>
<tr><td>router.tooLateBeforeAdd
    <td>Auction expired after the preprocess phase but before the augmentation phase.</td></tr>
<tr><td>router.tooLateBeforeRouting
    <td>Auction expired before being routed to agents.</td></tr>
<tr><td>router.tooLateToFinish
    <td>Auction expired before being retired.</td></tr>
<tr><td>postAuction.banker.account.*.attachedBids
    <td>Number of bids authorized for the account over a period of 10 seconds.</td></tr>
<tr><td>postAuction.banker.account.*.expiredCommitments
    <td>Number of inactive (expired) commitments still attached to the account.</td></tr>
<tr><td>postAuction.banker.account.*.detachedBids
    <td>Number of bids commited or cancelled for the account over a period of 10 seconds.</td></tr>
<tr><td>postAuction.banker.account.*.pendingCommitments
    <td>Number of active commitments associated to the account.</td></tr>
<tr><td>postAuction.banker.total.attachedBids
    <td>Number of bids authorized over a period of 10 seconds.</td></tr>
<tr><td>postAuction.banker.total.expiredCommitments
    <td>Number of inactive (expired) commitments.</td></tr>
<tr><td>postAuction.banker.total.detachedBids
    <td>Number of bids commited or cancelled over a period of 10 seconds.</td></tr>
<tr><td>postAuction.banker.total.pendingCommitments
    <td>Number of active commitments.</td></tr>
<tr><td>masterBanker.accounts
    <td>Number of accounts loaded into memory by the MasterBanker.</td></tr>
<tr><td>masterBanker.save.totalTimeMs
    <td>Time take in milliseconds to synchronize the contents of the redis database with the in memory accounts contained in the MasterBanker.</td></tr>
</table>