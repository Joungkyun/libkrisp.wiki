## NAME
***krisplookup*** - Obtain Country, ISP information of any IP address.

## SYNOPSIS
```c
krisplookup -[fhin] &lt; ipaddress | hostname &gt;
```

## DESCRIPTION
krisplookup  is  utility  to  get  information of Country and ISP about
specify ip address.

For example,

krisplookup oops.org

command prints follow informations.

```bash
[root@host ~]$ krisplookup naver.com
naver.com (125.209.222.142): 네이버비즈니스플랫폼 주식회사 (NHN-NET)
SUBNET    : 255.255.192.0
NETWORK   : 125.209.192.0
BROADCAST : 125.209.255.255
DB RANGE  : 125.209.192.0 - 125.209.255.255
NATION    : Korea, Republic of (KR)
[root@host ~]$
```

## OPTIONS
***-f***
> Specifies user database. Basically krisp database is  been  hard cording.   If  you  want  to  open other database file as krisp, using -f option.

***-h***
> Print help messages.

***-i***
> Print only isp code.

***-n***
> Print only country code.


## AUTHORS
JoungKyun.Kim &lt;http://joungkyun.github.com&gt;

## BUGS
Report to https://github.com/Joungkyun/libkrisp/issues

## COPYRIGHT
Copyright (c) 2016 JoungKyun.Kim &lt;http://oops.org&gt;

This api is follows ***LGPL 2.1***