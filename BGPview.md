BGPView is a simple API that allows consumers to view various types of analytics data about the current state and structure of the internet. This application makes it easy for you to access and utilize this information.

## Installation
This application wrriten by python3, so First you need install dependencis
```bash
pip install -r requirements.txt
```

Also you can add it to your PATH: 
> I consider your $HOME/bin/ is added to your PATH

```bash
chmod +x ./bgp.py

ln -s $PWD/bgp.py $HOME/bin/bgp

```

## Usage:
```bash
usage: bgp [-h] [-ref [REF ...]] [-o OUTPUT_FILE] [-i INPUT] [-f FILTER [FILTER ...]] [-s]

BGPview API

options:
  -h, --help            show this help message and exit
  -ref [REF ...]        Add your reference
  -o OUTPUT_FILE        Save data to a file
  -i INPUT, --input INPUT
                        Input
  -f FILTER [FILTER ...], --filter FILTER [FILTER ...]
                        Filters to apply
  -s, --silent          Silent mode

```
| ref | filters that works with ref|
|----------|----------|
|ip|s,v,p,r,l|
|asn|s,v,a,n,d,e|
|prefixes|s,v,4,6|
|peers|s,v,4,6|
|upstreams|s,v,4,6|
|downstreams|s,v,4,6|
|ixs|s,v|
|ix|s,v,n,w,t,o,m|
|prefix|s,v,i,a,c,p,n,d,e|
|search|s,v,4,6,a|

| Filter | Point to|
|----------|----------|
|s|status|
|n|name|
|d|description|
|a|asn|
|v|data|
|4|IPv4|
|6|IPv6|
|i|IP|
|e|email contacts|
|c|cidr|
|p|prefix/es|
|m|members|
|o|policy email|
|t|tech email|
|l|related prefix|
|r|rir|

When I have `-ref=ip` then I can use this filters `-fsvprl` and so on...

## Examples

```bash

# ASN
echo "216.239.38.120" | bgp -ref=asn

# ASN and return name
echo "216.239.38.120" | bgp -ref=asn -fn

# ASN and return name and description
echo "216.239.38.120" | bgp -ref=asn -fnd

# file as input
bgp -i=ips -ref=asn 

# stdin
whois 216.239.38.120 | grep CIDR | cut -f2 -d ":" | sed 's/[[:space:]]//g' | bgp -ref=prefix -fnd

# and more...
echo "20113" | bgp -ref=prefixes 
echo "20113" | bgp -ref=prefixes -fac
echo "20113" | bgp -ref=prefixes -fc
echo "20113" | bgp -ref=peers -fp
echo "20113" | bgp -ref=peers 
echo "20113" | bgp -ref=peers -fn
echo "20113" | bgp -ref=downstreams 
echo "20113" | bgp -ref=downstreams -fd
echo "20113" | bgp -ref=ixs 
echo "20113" | bgp -ref=ixs -fs | jq

```