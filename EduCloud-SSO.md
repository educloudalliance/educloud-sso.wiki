# Introduction

EduCloud SSO is [SAML2](http://en.wikipedia.org/wiki/Security_Assertion_Markup_Language) Identity Provider (IdP) for Social Media authentications (Facebook, Twitter, LinkedIn).
EduCloud SSO will act also as an IdP proxy for strong authentication methods and authentication methods provided by third-party (MePIN) or after Pilot possibly for authentication methods provided by LMS IdPs.

The chart below pictures the plan for the Pilot phase.

![EduCloud Pilot Authentication](https://raw.githubusercontent.com/koulutuksenpilvivayla/pilvivayla-development/master/images/educloud_pilot_auth.png "EduCloud Pilot authentication")

## How to register as Service Provider to EduCloud SSO

1. Install SAML2 Service Provider (SP) to the server where your service is. The Service Provider can be any software that implements SAML2 SP. If your service is written in PHP, might be easiest to use [SimpleSAMLphp](https://simplesamlphp.org/docs/stable/simplesamlphp-install) as a Service Provider. Quite easy to setup and robust open source option for SAML2 SP is [Shibboleth 2](https://www.switch.ch/aai/docs/shibboleth/SWITCH/2.5/sp/deployment/).

2. After successful installation, contact [EduCloud SSO administrator](mailto:ville.jyrkka-AT-samposoftware.com?subject=Request to join EduCloud SSO&cc=vesa.harkonen-AT-samposoftware.com).
 * Subject: "Request to join EduCloud SSO"
 * Attach your Service Provider metadata to email (XML or SimpleSAMLphp flat file format) OR give a link where to get the metadata
 * In the reply we will provide you EduCloud SSO IdP metadata, that you need to add as a trusted IdP to your SP configuration.

3. The last step is to integrate the session management to your application, the work amount depends on the platform your service is using. There might be ready to go plugins, or you might have to implement the integration by yourself

# Status 3-November-2014

![EduCloud Pilot Authentication](https://raw.githubusercontent.com/koulutuksenpilvivayla/pilvivayla-development/master/images/educloud_pilot_auth_status.png "EduCloud Pilot authentication")

##Done
SimpleSAMLphp is running on auth.pilvivayla.fi.

Facebook, Twitter and LinkedIN logins are in use already.

Role database is in production. 

Bazaar SP. 

CSM SP. Ubiikki's SP is done and in production.

LMS saml2 SP. Dream School and peda.net are done.

Role database is working, and in production.

##Under a work

MePIN SAML2 IDP. Under a testing.

LMS login. Dream school is working with IDP. Peda.net is working with OAuth.

Plenty of school informations still missing from role database.

### simpleSAMLphp - integrating via JWT, OpenID, OAuth, etc.
There are several open discussions requesting specific details about how to integrate simpleSAMLphp with authentication standards, protocols, etc:
* [JWT](https://groups.google.com/forum/#!topic/simplesamlphp/N5hLo_Rwb0A)
* [OpenID](https://groups.google.com/forum/#!topic/simplesamlphp/j28MndGmlls)
* [OAuth](https://groups.google.com/forum/#!topic/simplesamlphp/6Yo7fkEoHGA)


## Todo



# Links
* [Shibboleth SP](https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPGettingStarted)
* [SimpleSAMLphp SP](https://simplesamlphp.org/docs/stable/simplesamlphp-sp)

## JWT
  * [jwt.io](http://jwt.io/) - homepage
  * [IETF JWT draft specification](https://tools.ietf.org/html/draft-ietf-oauth-json-web-token-27)
  * [Auth with JWT](http://jpadilla.com/post/73791304724/auth-with-json-web-tokens)

### JWT + Django
  * [Django REST framework JWT](https://github.com/GetBlimp/django-rest-framework-jwt)
  * [JWT authentication with Django and Angular](http://jamesbrewer.io/2014/09/22/json-web-token-authentication-part-one/)

### JWT + Node.js
  * [Node.js JWT Simple](https://github.com/hokaccha/node-jwt-simple)
  * [Using JWT with Node.js](http://www.sitepoint.com/using-json-web-tokens-node-js/)