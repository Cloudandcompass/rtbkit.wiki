This document describes the JSON protocol used by the standard ad server connector.

##Impression Win Integration

The format for the Impression Win data source is:

```
{
    "timestamp":NUMBER,    // Floating pt, secs since epoch GMT, event ts
    "bidRequestId":STRING,
    "impid":STRING,
    "price":NUMBER         // Floating point
    "userIds": [           // Optional
            STRING_ARRAY
    ]
    "passback":STRING      // Optional
}
```

An example:

```
{
    "timestamp":1365517883.9742889404,
    "bidRequestId":"4BZkWjMDeAWZ",
    "impid":"604356",
    "price":0.8493150684931507,
    "userIds" : ["some-user-id", "another-user-id"]
}
```

The above fields are required. The userIds field is optional and only require an array of strings. The passback value is also optional and will take a string.

##Click Integration

The format for the Click data source is:

```
{
    "timestamp":NUMBER,    // Floating pt, secs since epoch GMT, event ts
    "bidRequestId":STRING,
    "impid":STRING,
    "type":STRING         // Value is always "CLICK"
}
```

An example:

```
{
    "timestamp":1365517883.9742889404,
    "bidRequestId":"4BZkWjMDeAWZ",
    "impid":"604356",
    "type":"CLICK"
}
```

##Conversion Integration (Optional)

Conversions should be collected for campaigns that have conversion ­related goals, typically CPA. Auction-matched is actually the only supported type of optimization.

For auction-matched conversions, RTBkit will attempt to resolve attribution of the conversion, associating the conversion with a particular auction and ad impression win. 

The format for an auction-matched Conversion data source, using `bidRequestId` and `impd` for attribution, is:

```
{
    "timestamp":NUMBER,    // Floating pt, secs since epoch GMT, event ts
    "bidRequestId":STRING,
    "impid":STRING,
    "type":STRING         // Value is always "conversion"
}
```

An example:

```
{
    "timestamp":1365517883.9742889404,\
    "bidRequestId":"4BZkWjMDeAWZ",
    "impid":"604356",
    "type":"CONVERSION"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
}
```

