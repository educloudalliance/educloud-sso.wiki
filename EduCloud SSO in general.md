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