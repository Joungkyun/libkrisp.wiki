## NAME
***krisp_version*** - return version of libkrisp

## SYNOPSIS
```c
#include <krisp.h>

char * krisp_version (void);
char * krisp_uversion (void);
```

## DESCRIPTION
***krisp_version*** API retruns version of libkrisp

***krisp_uversion*** API returns decimical version. Each version is construct
with three numbers. For example, 1.1.1 is to return with 001001001.

## RETURN VALUE
version strings.

## EXAMPLE
```c
#include <krisp.h>

int main (void) {
    printf ("%s\n", krisp_version ());
    printf ("%s\n", krisp_uversion ());

    return 0;
}
```

## AUTHORS
JoungKyun.Kim &lt;http://joungkyun.github.com&gt;

## BUGS
Report to https://github.com/Joungkyun/libkrisp/issues

## COPYRIGHT
Copyright (c) 2016 JoungKyun.Kim &lt;http://oops.org&gt;

This api is follows ***LGPL 2.1***