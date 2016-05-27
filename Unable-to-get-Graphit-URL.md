Hi,
My DemoStack RTBkit installation working fine, also verified graphite logger with test data.
Terminal 1
for i in {1..20}; do echo metric.example `number=$RANDOM; let "number %= 100"; echo $number` `date +%s` | nc 127.0.0.1 2003; sleep 60; done

Terminal 2
sudo /opt/graphite/bin/carbon-cache.py --debug start

i am getting  proper response. but unable to find the graphite URL information.

Thanks,
Laxman

