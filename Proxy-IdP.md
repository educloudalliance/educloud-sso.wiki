# Introduction

EduCloud Auth's central component is called Proxy IdP that is the main gateway between Service Providers, Authentication Providers and Opintopolku. Proxy IdP hides the varying technologies of multiple Authentication Providers behind one standard interface from Service Providers' perspective.

# Architecture

TODO

# Sequence diagram

The following diagram displays a (simplified) sequence for a user who authenticates to a Service Provider via Proxy IdP. The user can select the desired Authentication Provider himself.

The sequence contains an Authentication Provider that supports SAML, but in principle Proxy IdP may support other technologies too.

The prerequisite for the sequence is that the user has registered the link between his OID and Authn ID to RoleDB. See [Authn Selector Service](https://github.com/educloudalliance/educloud-sso/wiki/Authn-Selector-Service).

![](https://confluence.csc.fi/download/attachments/50857843/150306-proxyidp-sequence.png?api=v2)

# Interfaces

TODO