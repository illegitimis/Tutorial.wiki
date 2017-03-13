[OpenID Connect](http://openid.net/connect/) is an interoperable authentication protocol based on the OAuth 2.0 family of specifications. It uses straightforward REST/JSON message flows with a design goal of “_making simple things simple and complicated things possible_”. It’s uniquely easy for developers to integrate, compared to any preceding Identity protocol. 

An entity has multiple identities. Facebook extends OAuth with 'signed request' does the same thing as OpenID Connect.  

**(Identity, Authentication) + OAuth 2.0 = OpenID Connect** 

[Final OpenID Connect specifications](http://openid.net/2014/02/26/the-openid-foundation-launches-the-openid-connect-standard/) were launched on February 26, 2014.  

[The certification program](http://openid.net/2015/04/17/openid-connect-certification-program/) for OpenID Connect was launched on April 22, 2015.  Google, Microsoft, Ping Identity, ForgeRock, Nomura Research Institute, and PayPal OpenID Connect deployments were the first to self-certify conformance. 

 

IDP = identity provider = offer authentication as a service 

RP = relying party = app that outsources its authentication function to an IDP 

JWT = json web token = data structures with signatures 

> From <http://openid.net/connect/faq/>  


OpenID Connect is a simple identity layer that works over the top of OAuth 2.0. It uses the same underlying REST protocol, but adds consistency and additional security on top of the OAuth protocol.  

OAuth 2.0 _is _fundamentally _an authorisation protocol_, _not an authentication protocol _

> From <http://andrewlock.net/an-introduction-to-openid-connect-in-asp-net-core/>  

![sequence diagram](https://1drv.ms/i/s!As0cxZAk26SzjMAaEByL2Qz0DLP5LA)
