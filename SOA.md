# SOA

## [Microservices Architecture](https://app.pluralsight.com/library/courses/microservices-architecture/table-of-contents)

### services
+ services are **stateless**. No knowledge about previous requests is needed. All info about, customer, client type, previous interaction must be contained into the current request
+ interface contracts and backward compatibility

### Microservices
+ small service with a **single purpose**
+ **lightweight** communication mechanism, client/service to service
+ **technology agnostic** API, open protocol (like http rest)
+ has **its own** data storage
+ independently changeable/deployable: no upgrade of a single service will affect any interaction within the system
+ transactions are likely to be completed in a distributed fashion, by multiple pieces of software

### typical eCommerce
![](https://uz5oia.by3302.livefilestore.com/y4mwpYOLH51_DGJjNMVJ_LjgFJxw_T4oxelkCQVgCAPYJcHReu4M4CMze0qhfr7DYtcbaL23Bg0YjbZcI4LjLVRAoBGUlLOk6T8fQQmSrll8j32Lw7cNQSjrlFv5gc_cqbqNC9ybP0IzArKRzkObl3g8qeY-1Cf57fy_VwcMLBiOGfTvBc1moE1NmJoeC1SmSPiEcwfkRrDYjhXJIX0Skokdw?width=740&height=530&cropmode=none)


