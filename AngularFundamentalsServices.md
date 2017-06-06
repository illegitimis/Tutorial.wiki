# Creating and Using Angular Services

- an object that is used to encapsulate some sort of business logic, or just does some sort of work. just a **worker object**
- **often stateless**, although it isn't unusual for a service to _cache data that is accessed frequently_.
- It is **not accessed over the wire**, although it may be used to _perform operations that do go over-the-wire_, such as making AJAX calls
- Just an object that has methods and properties on it that we can **reuse**
- Registering a service with Angular is simple, and, once **registered**, it now becomes part of the Angular world and it can be used like any other Angular service. It can now be easily injected into your controllers and directives and filters and even into other services.
- _$scope param_ in controller is a service! do not use dollar sign for your own services.
- What you pass into the **factory** method is the _name of the service_, and then _a function that returns the object that will become that service_. 

## Built-in
![](https://gonhua.by3302.livefilestore.com/y4mVAD0zWAKIE_dUnvzChzwjJGmZ9YmB6iUPjBDKI5KQKGekWR4rotfGZiQhQhLQa0HrCYMb7G0Wfm-dJjYNnlTZoex9A2pqyyYyMtIs5Z361lOP70M20x19s-rGn1gL5lXHB9lcwy66gSU621CNUlM424fmQURCbzaN3bVdK4lJXDEHW9avMx321T81NQRcAUMYx3ZbTU0--m1onjRyXaMYg?width=256&height=201&cropmode=none)



[[<<|Angular-Fundamentals]]