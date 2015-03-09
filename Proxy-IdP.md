# Introduction

EduCloud Auth's central component is called _Proxy Identity Provider_ (IdP) that is the main gateway between Service Providers (SPs) and Authentication Providers (APs). Proxy IdP hides the varying technologies of multiple APs behind one standard interface from SPs' perspective: regardless of the AP, Proxy IdP returns the authenticated user's OID ("oppija ID" in Finnish) for the SP.

# Architecture

The following picture illustrates the relationships between the components.

![](https://confluence.csc.fi/download/attachments/50857843/150309-EduCloudAuth-Proxy-Arch.png?api=v2)

In addition to the components in the picture, [Authn Selector Service](https://github.com/educloudalliance/educloud-sso/wiki/Authn-Selector-Service) is a "special" SP from the Proxy IdP's perspective: instead of OID and role attributes, it will receive Authn ID (calculated by Proxy IdP) for the authenticated user in order to store it to RoleDB.

# Sequence diagram

The following diagram displays a (simplified) sequence for a user who authenticates to a Service Provider via Proxy IdP. The user can select the desired Authentication Provider himself.

The sequence contains an Authentication Provider that supports SAML, but in principle Proxy IdP may support other technologies too.

The prerequisite for the sequence is that the user has registered the link between his OID and Authn ID to RoleDB. See [Authn Selector Service](https://github.com/educloudalliance/educloud-sso/wiki/Authn-Selector-Service).

![](https://confluence.csc.fi/download/attachments/50857843/150306-proxyidp-sequence.png?api=v2)

# Interfaces

In the first version, SPs can request authentication and attributes from Proxy IdP solely using the (front-channel) SAML 2.0 Web SSO Profile. If needed, back-channel API (SAML 2.0 AttributeQuery and/or REST API) may be implemented later.

## Required Web UI views

### Authentication Provider -discovery view

The view displays the supported APs. The list may be affected by the SP-specific configuration and/or authentication level requirements in the SAML authentication request -message.

# Action Points / Work Packages

## Authn ID calculation

Input:

* AP ID (SAML: entityID)
* User ID (one attribute or a set of attributes)

Output:

* Privacy-preserving
* Unique

## SAML Profile definition

* Global role attributes (e.g. 'principal' vs. 'principal in school X')
* Communication between the SPs and IdPs
* Authentication levels (level of assurance)

## Communication with RoleDB (and Opintopolku)

## Back-channel API

If needed. SAML AttributeQuery (SOAP) vs. new REST API.