## NAME
***kr_range*** - Get ranges of ip address about given Country or ISP.

## SYNOPSIS
```c
#include <krisp.h>

typedef struct req_range {
    char          err[1024];  // get error messages
    char          data[1024]; // searching name of country or isp
    short         code;       // search type. KRISP_GET_COUNTRY or KRISP_GET_ISP
    short         verbose;    // verbose option
    int           count;      // rows of ranges
    KRNET_RANGE * ranges;     // data of ranges
} KRNET_REQ_RANGE;

int kr_range (KRNET_REQ_RANGE * range, KR_API * db);
```

## DESCRIPTION
***kr_range*** api searches whole range of given Country or ISP. Basically
***kr_range*** api enable to search with original krisp database.

After call the ***kr_range*** api, you must free ranges member
of ***KRNET_REQ_RANGE***.

## RETURN VALUE
On success, return 0 and otherwise return 1. No search result is
regared as success. Only DB error is regarded as failure.

## EXAMPLE
```c
#include <krisp.h>

int main (void) {
    KR_API * db;
    KRNET_API isp;
    char * addr = "kns.kornet.net";
    char * database = NULL;
    char err[1024];

    if ( kr_open (&db, database, err) == false ) {
        fprintf (stderr, "ERROR Connect: %s\n", err);
        return 1;
    }

    isp.verbose = false;
    // defined safecpy_256 in krispapi.h
    safecpy_256 (isp.ip, addr);
    if ( kr_search (&isp, db) ) {
        printf ("ERROR: %s\n", isp.err);
        kr_close (&db);
        return 1;
    }

    /*
     * long2ip is include libipcalc.
     * https://github.com/Joungkyun/libipcalc/wiki/API-long2ip
     * long2ip is returned in a statically allocated buffer, which
     * subsequent calls will overwrite. For thread safe, use long2ip_r.
     */
    printf ("%-15s %-15s %-20s", ip, isp.ip, isp.icode);
    printf ("%-15s ", long2ip (isp.start));
    printf ("%-15s %s", long2ip (isp.end), isp.iname);

    //
    // Get Ranges
    //
    {
        KRNET_REQ_RANGE range;
        int i;
        ulong mask;
        char start[16];
        char end[16];

        range.code = KRISP_GET_ISP;
        range.verbose = 0;
        range.ranges = NULL;
        range.count = 0;

        memest (range.data, 0, 1024);
        SAFECPY_1024 (range.data, isp.iname);

        if ( kr_range (&range, db) ) {
            fprintf (stderr, "ERROR: %s\n", range.err);
            SAFEFREE (range.ranges);
            kr_close (&db);
            return 1;
        }

        printf (
            "\nRange Traget: %s (%d line%s)\n\n",
            range.data,
            range.count,
            range.count ? "s" : ""
        );

        for ( i=0; i<range.count; i++ ) {
            long2ip_r (range.ranges[i].start, start);
            mask = guess_netmask (range.ranges[i].start, range.ranges[i].end);

            if ( network (range.ranges[i].start, mask) == range.ranges[i].start )
                printf ("%s/%d\n", start, long2prefix (mask));
            else
                printf ("%s %s\n", start, long2ip_r (range.ranges[i].end, end));
        }
    }

    SAFEFREE (range.ranges);
    kr_close (&db);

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

## SEE ALSO
[[kr_open(3)|API-kr_open]], [[kr_close(3)|API-kr_close]], [[kr_search(3)|API-kr_search]]