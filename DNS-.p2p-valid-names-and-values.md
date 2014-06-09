### Names

* Length 0 < length < 64
* consist of a-z, 0-9, and "-"
* Cannot begin or end with "-"
* Cannot begin with 0-9

Someone check this regex:
    /^[a-zA-Z0-9][a-zA-Z0-9-]{1,63}[a-zA-Z0-9]/


### Values

Values are strings of length 1023 or less. The owner of the domain can put up any value they want and come up with any standards for interpreting them. However, .p2p is intended to be used for a very specific use case and so there are some established conventions.

The following fields are "supported", meaning the client can optionally check for correct json formatting before making a transaction. This is for compatability with 3rd party apps. The blockchain does not care and only enforces a length requirement.


    "ip"
    a list of ipv4 addresses
    examples:

        {
            "ip":["127.0.0.1", "192.168.1.1"]
        }

    "ns"
    a list of nameservers
    examples:

        {
            ns: ["dns.dotp2p.io", "8.8.8.8"]
        }