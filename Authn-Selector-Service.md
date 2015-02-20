# Introduction

(Under construction)

EduCloud Auth has identified a component called _Authn Selector Service_ that is used for adding authentication methods for users holding oppija ID (OID) in Opintopolku. When user's oppija ID is known, the user (later Invitee) can be invited (by Invitator) to choose one or many authentication methods from the set of supported methods.

## Architecture

The following components have been identified:

- Selector Service: The Authn Selector Service described in this page
- Proxy IdP: SAML Identity Provider connected to supported authentication methods (see EduCloud SSO)
- RoleDB: Cache and API-proxy in between Selector Service and Opintopolku
- Opintopolku: The system containing user data (including oppija IDs)

Selector Service is used by Invitator for asking Invitees to add a link between authentication methods and their oppija IDs.

## Sequence diagram

## Required UI views