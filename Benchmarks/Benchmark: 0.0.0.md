# Version 0.0.0

This benchmark has been performed before the version 0.0.1 was released. Only with the proof-of-concept of the program finished. But will help with further versions to measure the performance of the proxy.

## Summary

| Site      | No Proxy | Proxy   | Proxy Through Docker | Result                                                        |
| --------- | -------- | ------- | -------------------- | ------------------------------------------------------------- |
| Reddit    | 3063ms   | 15536ms | 15828ms              | 5.07 times slower with proxy<br>5.16 times slower with docker |
| Pinterest | 2908ms   | 33301ms | 40087ms              | 11.5 times slower with proxy<br>13 times slower with docker   |
| Instagram | 1059ms   | 3508ms  | 3597ms               | 3.31 times slower with proxy<br>3.4 times slower with docker  |

## Instagram

### Docker Proxy

![With docker proxy](../assets/0.0.0/instagram/docker.png)

### Only Proxy

![Only proxy](../assets/0.0.0/instagram/proxy.png)

### No Proxy

![No proxy](../assets/0.0.0/instagram/no-proxy.png)

## Pinterest

### Docker Proxy

![With docker proxy](../assets/0.0.0/pinterest/docker.png)

### Only Proxy

![Only proxy](../assets/0.0.0/pinterest/proxy.png)

### No Proxy

![No proxy](../assets/0.0.0/pinterest/no-proxy.png)

## Reddit

### Docker Proxy

![With docker proxy](../assets/0.0.0/reddit/docker.png)

### Only Proxy

![Only proxy](../assets/0.0.0/reddit/proxy.png)

### No Proxy

![No proxy](../assets/0.0.0/reddit/no-proxy.png)
