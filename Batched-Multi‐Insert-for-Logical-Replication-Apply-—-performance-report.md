# Vanilla LR V/S batched vanilla LR

## No indexes

### Tuple-by-tuple insertion

```md
=========================================
               SUMMARY
=========================================
                                     COPY       INSERT
---                                  ----       ------
Publisher load (ms)                   546          712
Replication apply (ms)              10587        22660
Total (ms)                          11134        23372
Publisher WAL                       70 MB       115 MB
Subscriber WAL                     122 MB       123 MB
Publisher table size                89 MB        89 MB
Subscriber table size               89 MB        89 MB
Subscriber rows                   1000000      1000000

=========================================
               SUMMARY
=========================================
                                     COPY       INSERT
---                                  ----       ------
Publisher load (ms)                  6928        38785
Replication apply (ms)              64953        69396
Total (ms)                          71881       108181
Publisher WAL                      697 MB      1148 MB
Subscriber WAL                    2120 MB      2120 MB
Publisher table size               888 MB       888 MB
Subscriber table size              888 MB       888 MB
Subscriber rows                  10000000     10000000

=========================================
               SUMMARY
=========================================
                                     COPY       INSERT
---                                  ----       ------
Publisher load (ms)                 57422       144312
Replication apply (ms)             514139       674543
Total (ms)                         571561       818855
Publisher WAL                     6968 MB        11 GB
Subscriber WAL                      21 GB        21 GB
Publisher table size              8880 MB      8880 MB
Subscriber table size             8880 MB      8880 MB
Subscriber rows                 100000000    100000000
```

### Batch subscriber insertion

```md
=========================================
               SUMMARY
=========================================
                                     COPY       INSERT
---                                  ----       ------
Publisher load (ms)                   514          778
Replication apply (ms)               4210         4430
Total (ms)                           4724         5209
Publisher WAL                       70 MB       115 MB
Subscriber WAL                      70 MB        70 MB
Publisher table size                89 MB        89 MB
Subscriber table size               89 MB        89 MB
Subscriber rows                   1000000      1000000

=========================================
               SUMMARY
=========================================
                                     COPY       INSERT
---                                  ----       ------
Publisher load (ms)                  5385        35096
Replication apply (ms)              38690        39363
Total (ms)                          44076        74460
Publisher WAL                      697 MB      1148 MB
Subscriber WAL                     702 MB       701 MB
Publisher table size               888 MB       888 MB
Subscriber table size              888 MB       888 MB
Subscriber rows                  10000000     10000000

=========================================
               SUMMARY
=========================================
                                     COPY       INSERT
---                                  ----       ------
Publisher load (ms)                 56172       204234
Replication apply (ms)             400767       403412
Total (ms)                         456939       607647
Publisher WAL                     6968 MB        11 GB
Subscriber WAL                    7020 MB      7021 MB
Publisher table size              8880 MB      8880 MB
Subscriber table size             8880 MB      8880 MB
Subscriber rows                 100000000    100000000
```