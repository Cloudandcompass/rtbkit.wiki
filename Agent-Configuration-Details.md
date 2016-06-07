<table >
    <tbody>
        <tr><th >Name</th><th colspan="1" >Value</th><th >Description</th></tr><tr><td >account<p><strong>(Required)</strong></p></td><td colspan="1" ><span>Array of strings</span><p>e.g:</p>[”chevrolet”, “daa”, “april"]</td><td ><p>Who to bill this to?<br><span >Corresponds to banker account name separated by colons</span></p>e.g: chevrolet:daa:april</td></tr><tr><td >externalId</td><td colspan="1" >Int<p>e.g:</p><p>45</p></td><td ><p>Simplifies id reconciliation with external systems</p></td></tr><tr><td >requiredId</td><td colspan="1" >Array of strings<p>e.g:</p><p><span>[“id1”,”id2"]</span></p></td><td ><p>This field should be used to indicate what User IDs are available in the bid request. These are normally added by the augmenters to attach first or third party data to the bid request.</p></td></tr><tr><td >roundRobin</td><td colspan="1" ><p>JSON</p><table    ><tbody><tr><td >{
    “group” : STRING
}</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
    “group” : “string”
}</td></tr></tbody></table></td><td ><p>Will effectively load balance requests between agents of the same group.</p><p>&nbsp;</p><p>&nbsp;</p></td></tr><tr><td ><p>bidProbability</p></td><td colspan="1" ><p>Double (Between 0 and 1.0)</p><p>e.g:</p><p>0.01</p></td><td ><p>A mechanism for pacing.</p><p>It will randomly drop some % of the traffic once it passed filtering.</p><p>So, let's say you have a campaign that wants to spend 10$ over a month and that each time you bid, you end up sending 0.01$ of that 10$. This means you can only do 1000 bids. Depending on your filtering and your incoming QPS, your agent will need to answer "no bid" for everything except 1000 of those auctions. For example, if the agents sees 100K auction during that month, it needs to do that 99% of the time. Thus, it can leave the bid probability to 100% and answer "do bit" 99% of the time or ask the router to do it upstream with a bid probability of 1%. Both work, the latter is just more efficient.</p></td></tr><tr><td colspan="1" >minTimeAvailableMs</td><td colspan="1" ><p>Double (&gt;= 0)</p><p>e.g:</p><p>5</p></td><td colspan="1" >Minimum time available to bidder in Milliseconds</td></tr><tr><td colspan="1" >maxInFlight</td><td colspan="1" ><p>Int (&gt;=0)</p><p>e.g:</p><p>10</p></td><td colspan="1" >&nbsp;An Agent can tell the core that it can only operate on a certain number of bid requests simultaneously, and the Core will honour this by only keeping this number of bid requests "in flight" at any one time.</td></tr><tr><td colspan="1" >userPartition</td><td colspan="1" ><p>JSON</p><table    ><tbody><tr><td >{
    “hashOn” : STRING,
        “modulus” : INT,
        “includeRanges" : ARRAY OF INT PAIRS FIRST AND LAST
}</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
    “hashOn” : “random”,
        “modulus” : 17,
        “includeRanges” : [ [0,5], [12,16] ]
}</td></tr></tbody></table></td><td colspan="1" ><p>Describes a way in which users are partitioned consistently in order to allow for A/B testing.</p><p>&nbsp;</p><p><span>hashOn values: “null”, “random”, “exchangeId”, “providerId”, “ipua"</span></p></td></tr><tr><td colspan="1" >urlFilter</td><td colspan="1" ><p>JSON IncludeExclude array of REGEX:</p><table    ><tbody><tr><td >{
“include” :[“REGEX”],
    “exclude” :[“REGEX”]
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
        “include” :[“^google.com”],
            “exclude” :[“yahoo.*.com”]
    }</td></tr></tbody></table></td><td colspan="1" >Include/Exclude list of regex’s to match URLs</td></tr><tr><td colspan="1" >hostFilter</td><td colspan="1" ><table    ><tbody><tr><td >{
        “include” :[“STRING"],
            “exclude” :[“STRING"]
    }</td></tr></tbody></table><p>e.g:</p><p>&nbsp;</p><table    ><tbody><tr><td >{
        "include" :["com","google.com","bob.org"],
            "exclude" :[]
    }</td></tr></tbody></table></td><td colspan="1" ><p>Include/Exclude list of strings for matching domains and subdomains</p><p>The provided example, numbering the items as (1),(2) and (3) would match as follows for the domains:</p><p><span>“site.google.com” -&gt; (1) and (2)</span></p><p><span><span>“google.com” -&gt; (1) and (2)</span></span></p><p><span><span><span>“com” -&gt; (1)</span></span></span></p><p><span><span><span><span>“blah.com” -&gt; (1)</span></span></span></span></p><p><span><span><span><span><span>“bob.org” -&gt; (3)</span></span></span></span></span></p></td></tr><tr><td colspan="1" >locationFilter</td><td colspan="1" ><table    ><tbody><tr><td >{
        “include” :[“REGEX"],
            “exclude” :[“REGEX"]
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
        “include” :[“CAN”, “^US"],
            “exclude” :[“^US:NY"]
    }</td></tr></tbody></table></td><td colspan="1" ><p>Include/Exclude list of regex’s applied to the full location string.</p><p>Full Location String format: COUNTRY:REGION:CITY:POSTAL:DMA:METRO</p><p>Country Code: ISO-3166-1 Alpha-3 (e.g Canada -&gt; CAN) // Care if exchanges using 2 letter codes, need to check</p><p>Region Code: ISO-3166-2 or FIPS (e.g Canada 10 Provinces, 3 Territories -&gt; CA-AB, CA-QC, etc...)</p><p>DMA: Designated Market Area</p><p>&nbsp;</p></td></tr><tr><td colspan="1" >languageFilter</td><td colspan="1" ><table    ><tbody><tr><td >{
“include” :[“STRING"],
    “exclude” :[“STRING"]
    }</td></tr></tbody></table><p>e.g:</p><p>&nbsp;</p><table    ><tbody><tr><td >{
        “include” :[“en”,”fr"],
            “exclude” :[“es"]
    }</td></tr></tbody></table></td><td colspan="1" ><p>Include/Exclude list of strings for matching languages</p><p>&nbsp;</p></td></tr><tr><td colspan="1" >exchangeFilter</td><td colspan="1" ><table    ><tbody><tr><td >{
        “include” :[“STRING"],
            “exclude” :[“STRING"]
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
        “include” :[“rubicon"],
            “exclude” :[“adx"]
    }</td></tr></tbody></table></td><td colspan="1" ><p>Include/Exclude list of strings for matching exchanges</p></td></tr><tr><td colspan="1" >segmentFilter</td><td colspan="1" ><table    ><tbody><tr><td >{
        “STRING-NAME” : {
            “include” :[“STRING"],
                “exclude” :[“STRING”],
                “excludeIfNotPresent”: BOOLEAN,
                “applyToExchanges” : {
                    “include” : [“STRING”],
                    “exclude” : [“STRING”]
                }
        },
            ...
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
        “categories” : {
            “include” :[“IAB1”,”IAB1-1"],
                “exclude” :[“IAB3"]
        },
            “colors” : {
                “include” :[“red”],
                “exclude” :[“black"]
            }
    }</td></tr></tbody></table></td><td colspan="1" ><p>Segment filters names user defined in bid request.</p><p>Name is a string.</p><p>Include/Exclude list of strings to match against</p><p>ExcludeIfNotPresent: This applies to the segment names or types. If this segment name is not present in the bid request then exclude from bidder.</p><p>ApplyToExchanges: The result of a segment filter should be ignored whether it succeeded or not if the exchange filter failed for that segment.<br> (Applies to both Inc/Exc and ExcludeIfNotPresent)&nbsp;</p><p>&nbsp;</p><div>The <strong>segment approach</strong> would be to define a segment called "device" and store a value of "mobile" there and then your configuration would have {... segmentFilter: { device: { include: ["mobile"]} } ...}. The difference between segments and tags is that tags are all one big namespace whereas segments each have their own namespace.</div></td></tr><tr><td colspan="1" >tagFilter</td><td colspan="1" ><p>SegmentInfo JSON See description.</p><table    ><tbody><tr><td >{
        “include” :[“STRING"],
            “exclude” :[“STRING”],
            “excludeIfNotPresent”: BOOLEAN,
            “applyToExchanges” : {
                “include” : [“STRING”],
                “exclude” : [“STRING”]
            }
    }
</td></tr></tbody></table><p>e.g:</p><p>&nbsp;</p><table    ><tbody><tr><td >{	...
    “tagfilter” : {
        “include” :[“mobiledevice”],
            “exclude” :[]
    },
        ...
}</td></tr></tbody></table></td><td colspan="1" ><div>With the <strong>tag approach</strong>&nbsp;your parser could store that information in the bid request object with a tag such as "mobiledevice" and your agent configuration could have {...tagFilter: {include:["mobiledevice"]}...} in it.&nbsp;</div></td></tr><tr><td colspan="1" >augmentations</td><td colspan="1" ><table    ><tbody><tr><td >{
    “STRING-NAME” : {
        “required”: BOOLEAN,
            “config”: { JSON },
            “filters” : {
                “include”:[“STRING”], “exclude”:[“STRING”]
            }
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >    "augmentations": {
        "freq-rec": {
            "required": true,
                "config": {"maxPerDay": 10},
                "filters": { "include": [], "exclude": ["too-many"] }
        }
    },</td></tr></tbody></table></td><td colspan="1" ><div>The <strong>augmentation tags</strong> are similar to the tag case but instead of your bid request parser doing this work, you would define an augmenter which would do it.</div></td></tr><tr><td colspan="1" >foldPositionFilter</td><td colspan="1" ><p>JSON IncludeExclude array of AdPosition Enum:</p><table    ><tbody><tr><td >{
        “include” :[“STRING or INT?”],
            “exclude” :[“STRING or INT?”]
    }</td></tr></tbody></table><p>e.g:</p><p>&nbsp;</p><table    ><tbody><tr><td >{
        “include” :[“ABOVE”],
            “exclude” :[“SIDEBAR”]
    }</td></tr></tbody></table></td><td colspan="1" ><p>AdPosition values:</p><p>UNSPECIFIED = -1, ///&lt; Not explicitly specified<br><span >UNKNOWN = 0,<br></span><span >ABOVE = 1,<br></span><s><span >BETWEEN_DEPRECATED = 2,<br></span></s><span >BELOW = 3,<br></span><span >HEADER = 4,<br></span><span >FOOTER = 5,<br></span><span >SIDEBAR = 6,<br></span><span >FULLSCREEN = 7</span></p><p><span ><br></span></p><p><span ><span>NOTE: Question sent on mailing list</span></span></p></td></tr><tr><td colspan="1" >hourOfWeekFilter</td><td colspan="1" ><table    ><tbody><tr><td >{
    “hourlyBitmapSundayMidnightUtc” : “168 CHARACTER STRING of 1 or 0"
}</td></tr></tbody></table><p>e.g:</p><p>NOTE: String should have no carriage returns, only done this way for presentation within the table</p><p>&nbsp;</p><table    ><tbody><tr><td >{
    “hourlyBitmapSundayMidnightUtc” :
        “000000001111111111111111
        111111111111111111111111
        111111111111111111111111
        111111111111111111111111
        111111111111111111111111
        000000000000000000000000
        000000000000000000000000"
}</td></tr></tbody></table></td><td colspan="1" ><p>bitset&lt;168&gt; represented as STRING in JSON</p><p>1 or 0 only allowed</p><p>Some examples of dates and times and their equivalent hour of week:</p><div ><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >06</span><span >,</span> <span >24</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >0</span><span >);</span></div><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >06</span><span >,</span> <span >24</span><span >,</span> <span >1</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >1</span><span >);</span></div><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >06</span><span >,</span> <span >25</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >24</span><span >);</span></div><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >06</span><span >,</span> <span >25</span><span >,</span> <span >23</span><span >,</span> <span >59</span><span >,</span> <span >59</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >47</span><span >);</span></div><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >06</span><span >,</span> <span >26</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >48</span><span >);</span></div><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >06</span><span >,</span> <span >30</span><span >,</span> <span >23</span><span >,</span> <span >59</span><span >,</span> <span >59</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >167</span><span >);</span></div><div >&nbsp;&nbsp;&nbsp;&nbsp;<span >BOOST_CHECK_EQUAL</span><span >(</span><span >Date</span><span >(</span><span >2012</span><span >,</span> <span >07</span><span >,</span> <span >1</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >,</span> <span >0</span><span >).</span><span >hourOfWeek</span><span >(),</span> <span >0</span><span >);</span></div></div></td></tr><tr><td colspan="1" >blacklist</td><td colspan="1" ><table    ><tbody><tr><td >{
    “type” : “STRING_BLACKLISTTYPE”,
        “time” : DOUBLE,
        “scope” : “STRING_BLACKLISTSCOPE"
}</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
    “type” : “user”,
        “time” : 10.5,
        “scope” : “agent"
}</td></tr></tbody></table></td><td colspan="1" ><p>BlacklistType:<br> “off", ///&lt; Don't blacklist<br> “user", ///&lt; Blacklist the user<br> “user_site" ///&lt; Blacklist the user on the given site</p><p><span ><br></span></p><p><span >BlacklistScope:</span></p><p>“<span >agent", ///&lt; Blacklist for the agent<br></span>“<span >account" ///&lt; Blacklist for an account</span></p></td></tr><tr><td colspan="1" >visits</td><td colspan="1" ><table    ><tbody><tr><td >{
    “channels” : [“STRING”],
    “includeUnmatched” : BOOLEAN
    }</td></tr></tbody></table></td><td colspan="1" ><p>List of channels for which we subscribe to post-impression visit events</p><p>&nbsp;</p><p>IncludeUnmatched boolean indicates if we include visits not matched to a conversion</p></td></tr><tr><td colspan="1" ><s>bidControl</s></td><td colspan="1" ><table    ><tbody><tr><td >{
        “type” : “STRING_TYPE”,
            “fixedBidCpmInMicros” : INT
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
        “type” : “relay_fixed”,
            “fixedBidCpmInMicros” : 50000
    }</td></tr></tbody></table></td><td colspan="1" ><p>NOT IMPLEMENTED ANYWHERE IN RTBKIT: <a href="https://groups.google.com/a/rtbkit.org/d/msg/discuss/WrSIz9XsmA8/9u7DeHDeAowJ">https://groups.google.com/a/rtbkit.org/d/msg/discuss/WrSIz9XsmA8/9u7DeHDeAowJ</a></p><p>&nbsp;</p><p>Type:</p><p>“relay” : Relay to agent which will compute the price</p><p>“relay_fixed” : Relay to agent but bid fixed price</p><p>“fixed” : Fixed bid and don’t relay</p></td></tr><tr><td colspan="1" >winFormat</td><td colspan="1" ><p>“STRING"</p><p>e.g:</p><p>“full"</p><p>&nbsp;</p></td><td colspan="1" ><p>Allowed values:</p><p>“full"</p><p>“lightweight"</p><p>“none"</p></td></tr><tr><td colspan="1" >lossFormat</td><td colspan="1" ><p>“STRING"</p><p>e.g:</p><p>“full"</p><p>&nbsp;</p></td><td colspan="1" ><p>Allowed values:</p><p>“full"</p><p>“lightweight"</p><p>“none"</p></td></tr><tr><td colspan="1" >errorFormat</td><td colspan="1" ><p>“STRING"</p><p>e.g:</p><p>“full"</p><p>&nbsp;</p></td><td colspan="1" ><p>Allowed values:</p><p>“full"</p><p>“lightweight"</p><p>“none"</p></td></tr><tr><td colspan="1" >providerConfig</td><td colspan="1" ><table    ><tbody><tr><td >{
“STRING_EXCHANGE_NAME” :&nbsp;{
    JSON
},
    ...
    }</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >{
        “rubicon” : {
            “seat” : “234”,
                “adomain” : [“rtbkit.org”],
                “crid” : “creative_one"

        },
            “nexage” : {
                “seat” : “45”,
                “crid” : “creative_1"
            }
    }</td></tr></tbody></table></td><td colspan="1" >Contains exchange specific configuration</td></tr><tr><td colspan="1" >creatives</td><td colspan="1" ><p>ARRAY of CREATIVE JSON</p><table    ><tbody><tr><td >[{ 	"id": INT,
        “name”: STRING,
        “width”: INT,
        “height” : INT,
        “providerConfig” : {JSON SEE DESCRIPTION},
        “languageFilter” : {JSON SEE DESCRIPTION},
        “locationFilter” : {JSON SEE DESCRIPTION},
        “exchangeFilter” : {JSON SEE DESCRIPTION}
    },
    …
    &nbsp;]</td></tr></tbody></table><p>e.g:</p><table    ><tbody><tr><td >...
    "creatives": [ 
{
    "id": 1, "width": 300, "height": 250,
    "providerConfig": {
        "supplySourceX": {
            "markup": "markup goes here",
            "attributes": ["alcohol"],
            ...
        },
        ...
    } 
}, 
    ...
    ],
    ...</td></tr></tbody></table></td><td colspan="1" ><p>NOTE:</p><p>width and height can be represented in multiple formats:</p><table     ><tbody><tr><td >…
    “width”: 300,
    “height” : 100,
    …</td></tr></tbody></table><table     ><tbody><tr><td >…
    “format” : { “width”: 300, “height” : 100},
    …</td></tr></tbody></table><table     ><tbody><tr><td >…
    “format” : “300x100"
    …</td></tr></tbody></table></td></tr></tbody></table>
