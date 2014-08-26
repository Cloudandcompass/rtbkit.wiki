## Frontend and Backend Server Configuration

First lets define two words:

* Frontend: Server sitting the closest to the web client, which could also be called the "cluster head."
* Backend: Each of the servers sitting behind the frontend machine(s).

In this setup the backend servers would have carbon and graphite-web installed and configured. The RTBkit components running on that machine would log to their local carbon at 127.0.0.1 and prepend all keys with a prefix that is unique to that machine, i.e. - `installation.location.host.my-metric`. If you were to point a web browser to the graphite-web running on that server you would see all the metrics logged on to that machine.

Then on the frontend machine, a graphite-web instance would be running with a modified local_settings.py that includes the `CLUSTER_SERVERS` statement like so:

    CLUSTER_SERVERS = [
        'my-backend-server1:80',
        'my-backend-server2:80',
        'my-backend-server3:80',
    ]

## Collecting and Aggregating Data From Multiple Hosts

If you have the exact same metric on two or more machines, the reply from the machine received last will overwrite earlier replies. Which makes it very important that replies are unique per machine and that stars are then used to display them.

An example:

    mybidder.new-york.server1.router.bids
    mybidder.new-york.server2.router.bids
    mybidder.new-york.server3.router.bids
    mybidder.new-york.server4.router.bids

The following metrics can be aggregated like so:

    sum(mybudder.new-york.server*.router.bids)

The graphite-web frontend node, which is configured by the `CLUSTER_SERVERS` value, works like this:

* A call for a metric comes in like `sum(mybudder.new-york.server*.router.bids)`
* The frontend node asks the backend servers for a list of keys matching `mybidder.new-york.server*.router.bids`

The backend servers return a list of maching keys:

    mybidder.new-york.server1.router.bids
    mybidder.new-york.server2.router.bids
    mybidder.new-york.server3.router.bids
    mybidder.new-york.server4.router.bids

Those keys are added to a list, the frontend node then queries each backend node again for the values of those expanded keys.

The values are added to a dictionary keyed based on the previous list like so:

    { "mybidder.new-york.server1.router.bids": [value1, value2, value3, ...],
      "mybidder.new-york.server2.router.bids": [],
      "mybidder.new-york.server3.router.bids": [],
      "mybidder.new-york.server4.router.bids": [] }

If two nodes were to reply the same key, then the value for that key would be overwritten by the last node that returned.

