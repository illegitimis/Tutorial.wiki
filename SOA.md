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
![](https://g7xqqg.by3302.livefilestore.com/y4mM1Fa_CB3EE-CmgJq3TFUTmXdV3opFhbxt22QZXf6yoC0aEVGTEtMtfMopxrPgyxO6AJpAAnBl_gULXGCC6mCBQza1638iG9nYYiDqI69neYxlRttEMwLXZIql3nu_GpmFIgxpgGX9nCR-YTXgVZtBxN3gkYijNZ-ClkZhgMnXdXOfy3IdHgeMO9NcbeZ44WpzOSt55IgqeJh-z91Xfay8A?width=501&height=260&cropmode=none)
+ **high cohesion**: single responsibility principle and oop encapsulation
+ **autonomous**: a change in one microservice won't force a change in another, loose coupling oop fulfillment, honor contracts from one version to another
+ **business domain centric**: should represent a business function/domain. bounded context from ddd, identify boundaries or seams. responsive to business change.  
+ **resilience**, embrace failure when it happens, degrading functionality or offering defaults. Network errors/unavailability, internet delays.
+ **observable**: central monitoring, central logging. quick deployment requires feedback. data used for planning and scaling. 
+ **automation**: manual regression testing, integration feedback on check-in. 



### monolith
+ all modules packed together, no division, tightly coupled, intertwined
+ keeps growing as long as you add app functionality, no restriction in size
+ scaling implies duplication of the whole

### Typical eCommerce 

the monolith
![](https://vbp2kg.by3302.livefilestore.com/y4maefbFKJEPiUaYXT-nqQiAKoLY2c-jo_T_Vyj5MUm-XuiO7kTlTqXi6J_SPh1bMzJYtF43vpBMVb8Mi2J0vF22hWZiSSENDJ0OPIM8HTPET7te4dmjPujLctCyd2WaRYZo6-PVea1pRtBGiKE5aO0F-nzHD68Lesmut-SLprhAGBL801u6nH1pMKrsZZsDrdXL5dqxbbwlxZBiJmOFGbu2w?width=849&height=595&cropmode=none)

microservices
![](https://uz5oia.by3302.livefilestore.com/y4mwpYOLH51_DGJjNMVJ_LjgFJxw_T4oxelkCQVgCAPYJcHReu4M4CMze0qhfr7DYtcbaL23Bg0YjbZcI4LjLVRAoBGUlLOk6T8fQQmSrll8j32Lw7cNQSjrlFv5gc_cqbqNC9ybP0IzArKRzkObl3g8qeY-1Cf57fy_VwcMLBiOGfTvBc1moE1NmJoeC1SmSPiEcwfkRrDYjhXJIX0Skokdw?width=740&height=530&cropmode=none)


