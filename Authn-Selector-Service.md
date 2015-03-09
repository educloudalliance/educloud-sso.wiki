# Introduction

(Under construction)

EduCloud Auth has identified a component called _Authn Selector Service_ that is used for adding authentication methods for users holding student ID ("oppija ID" in Finnish, OID for short) in Opintopolku. When user's oppija ID is known, the user (later Invitee) can be invited (by Invitator) to choose one or many authentication methods from the set of supported methods.

## Architecture

The following components have been identified:

- Selector Service: The Authn Selector Service described in this page
- [Proxy IdP](https://github.com/educloudalliance/educloud-sso/wiki/Proxy-IdP): SAML Identity Provider connected to supported authentication methods
- RoleDB: Cache and API-proxy in between Selector Service and Opintopolku
- Opintopolku: The system containing user data (including oppija IDs)

Selector Service is used by Invitator for asking Invitees to add a link between authentication methods and their oppija IDs. Initially the links are stored in RoleDB.

## Sequence diagram

The following diagram displays a (simplified) sequence of two alternative scenarios:

- User is invited via email and/or SMS
- Invitator asks User to add authentication method "live"

Proxy IdP acts as a bridge in between Selector Service and authentication providers/methods as RoleDB stands in between Selector Service and Opintopolku APIs.

![](https://confluence.csc.fi/download/attachments/50857843/150220-selector-service.png?api=v2)

## Interfaces

In the first version, Selector Service can solely be used via Web browser. If needed, REST API may be implemented later on.

### Required Web UI views

For Invitator:

- Front-end for searching users from RoleDB/Opintopolku
- Selecting users who are invited + invitation method
- "Live use case"

For Invitee:

- Token-input (e.g. from SMS -> Web)
- "Add additional authentication methods"