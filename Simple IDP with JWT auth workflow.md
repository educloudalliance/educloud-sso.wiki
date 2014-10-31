This page describes a simple JWT based workflow for providing IDP functionality from LMS or other system with local user database to other systems (SP) wanting to authenticate users.

IDP and SP share a common secret key to be used to sign and validate JWT. IDP should also check return_to -addresses and only allow redirects to preconfigured domains. Since JWT is not encrypted, all communication should use https.

1. SP redirects end user to IDP authentication endpoint address with return_to-parameter containing URL encoded address where the SP wants the JWT data to be returned.

Example:
https://idp.example.com/jwtauth?return_to=https%3A%2F%2Fsp.example.com%2Fsso%2Fjwt%3Fdata1%3Dfoo%26data2%3Dbar

2. IDP checks the query (return_to validation) and end users login state/session.

3. If end user has no valid session to IDP service, he must authenticate using IDP normal athentication methods and establish session. If user already has valid session to IDP, then the process goes automatically to the next step. IDP can optionally at this point inform the end user once or every time about the authentication process to SP and data to be sent to the SP.

4. IDP collects the data to be send to SP from its local user database and encodes it to JWT signed with secret key.

Example data:

{
  "sub": 1234567890,
  "name": "John Doe",
  "admin": true
}

5. IDP redirects the user to the SP return_to address with JWT added as extra parameter.

Example:
https://sp.example.com/sso/jwt?data1=foo&data2=bar&jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOjEyMzQ1Njc4OTAsIm5hbWUiOiJKb2huIERvZSIsImFkbWluIjp0cnVlfQ.eoaDVGTClRdfxUZXiPs3f8FmJDkDE_VCQFXqKxpLsts

6. SP checks the query and decodes the JWT from the parameter.

7. SP uses the data it gets from the JWT to do its magic.

To do:

* How to handle and communicate errors in and between IDP and SP?

Links and tools on the subject:

* http://jwt.io/
* https://api.opinsys.fi/v3/sso/developers
* https://github.com/firebase/php-jwt

