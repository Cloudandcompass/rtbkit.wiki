When you run RTBkit using the provided launcher facility, it creates a tmux shell for you with panes for each running service.

Here is how to read the data in the Router window:
<pre>
Event Type                 EventCount TimeSpent(us) TimeSpent(%) AvgTimeSpent(us)

BID                                  79      10563   0.11%   133.71us/call
CONFIG                                1         42   0.00%    42.00us/call
HEARTBEAT                            10        191   0.00%    19.10us/call
HELLO                                 1         63   0.00%    63.00us/call
PONG0                                 9        260   0.00%    28.89us/call
PONG1                                 9        152   0.00%    16.89us/call
asleep                              359    9899343  98.60% 27574.77us/call
checks                              358        271   0.00%     0.76us/call
doConfig                            359        751   0.01%     2.09us/call
doStartBidding                      359       5567   0.06%    15.51us/call
doSubmitted                         359     122728   1.22%   341.86us/call
</pre>