`dns_show example` shows a "practical" subset of all dns metadata we have. `value` is a json object serialized into a string. 

    {
        "name" : "example",
        "value" : "{\"ip\":\["162.243.219.145\"]}",
        "ns": ["dns.dotp2p.io", "8.8.8.8"]
    }

`dns_show example value`

    "{\"ip\":[\"162.243.219.145"]}"

There is a special selection method for deserializing the "value". It returns an error if it does not pass the same validation that the optional update format check does.

`value_show example`

    {
        "ip": ["162.243.219.145"]
    }