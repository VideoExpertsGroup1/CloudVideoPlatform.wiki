# VXG Cloud Video Platform integration guide

This is guide has short description for integration your AccountProvider (Accp) with CloudVideoPlatform (ServiceProvider, svcp).

## Use PHP

First you need has server with:
* Apache2/nginx 
* Database MySQL
* PHP
* Modules for Apache2-PHP/nginx-PHP
* Modules for PHP-MySQL
* Modules for PHP-PDO

Usually you already has web-site and just need integrate with svcp.

## 1 Generate credentials
### 1.1 Generated private key and certificate

Base item: http://www.akadia.com/services/ssh_test_certificate.html

Bash-commands:

	$ sudo mkdir -p /usr/share/accp/crt
	$ cd /usr/share/accp/crt
	$ sudo openssl genrsa -des3 -out private.secure.pem 1024
	$ sudo openssl rsa -in private.secure.pem -out private.pem
	$ sudo openssl req -new -key private.pem -out server.csr
	$ sudo openssl x509 -req -days 365 -in server.csr -signkey private.pem -out server.crt
	$ sudo chmod 665 -R ../crt

Where
* private.pem is your private key (keep it)
* server.crt – your certificate (need send to us for registration)

### 1.2 Generate client_id and secret

* client_id  (10 numbers)
* client secret (40 chars)

For example:

	client_id = 8338669778
	client_secret = KZX6ndQsqGJk5W9ZW20h32sqmxOnLl5A79ikLviF

### 1.3 Where get issuer and vendor
### 1.3.1 Issuer

Your’s web-site url + /openid 
For example:

	issuer = "http://cnvrclient2.videoexpertsgroup.com/openid"

### 1.3.2 Vendor

Your Company Name by format in uppercase without spaces (max 10 characters)

*For example:*

	VXG
	VXG_DEV

### 1.3 Generate private and public key

Private key:

	$ cd /var/www/
	$ openssl genrsa -out privkey.pem 2048

Public key:

	$ cd /var/www/
	$ openssl rsa -in privkey.pem -pubout -out pubkey.pem

You need this for admin channel to svcp from your accp

### 1.4 List of parameters for integration with Cloud Video Platform

We need from you: 
* client_id
* client_secret
* issuer
* vendor
* server.crt
* Names of access points: 
  -  /openid/token: http://your_accp/openid/token.php
  -  /openid/authorize: http://your_accp/openid/authorize.php
  -  /openid/userinfo: http://your_accp/openid/userinfo.php
  -  /openid/jwks: http://your_accp/openid/jwks.php or http://your_accp/openid/jwks


## 2 Authorization (Openid+OAuth2)
### 2.1 New database tables

You can look here full sql file: https://github.com/VideoExpertsGroup/oauth2-server-php/blob/develop/example/jwks/tables.sql

SQL:

	CREATE TABLE oauth_access_tokens (
	  access_token         VARCHAR(40)    NOT NULL COMMENT 'System generated access token',
	  client_id            VARCHAR(80)             COMMENT 'OAUTH_CLIENTS.CLIENT_ID',
	  user_id              VARCHAR(80)             COMMENT 'OAUTH_USERS.USER_ID',
	  expires              TIMESTAMP      NOT NULL COMMENT 'When the token becomes invalid',
	  scope                VARCHAR(4000)           COMMENT 'Space-delimited list of scopes token can access',
	  PRIMARY KEY (access_token)
	);

	CREATE TABLE oauth_authorization_codes (
	  authorization_code   VARCHAR(40)    NOT NULL COMMENT 'System generated authorization code',
	  client_id            VARCHAR(80)             COMMENT 'OAUTH_CLIENTS.CLIENT_ID',
	  user_id              VARCHAR(80)             COMMENT 'OAUTH_USERS.USER_ID',
	  redirect_uri         VARCHAR(2000)           COMMENT 'URI to redirect user after authorization',
	  expires              TIMESTAMP      NOT NULL COMMENT 'When the code becomes invalid',
	  scope                VARCHAR(4000)           COMMENT 'Space-delimited list scopes code can request',
	  id_token             TEXT                    COMMENT 'JSON web token used for OpenID Connect',
	  PRIMARY KEY (authorization_code)
	);

	CREATE TABLE oauth_clients (
	  client_id            VARCHAR(80)   NOT NULL COMMENT 'A unique client identifier',
	  client_secret        VARCHAR(80)            COMMENT 'Used to secure Client Credentials Grant',
	  redirect_uri         VARCHAR(2000)          COMMENT 'Redirect URI used for Authorization Grant',
	  grant_types          VARCHAR(80)            COMMENT 'Space-delimited list of permitted grant types',
	  scope                VARCHAR(4000)          COMMENT 'Space-delimited list of permitted scopes',
	  user_id              VARCHAR(80)            COMMENT 'OAUTH_USERS.USER_ID',
	  PRIMARY KEY (client_id)
	);

	CREATE TABLE oauth_jti (
	  issuer              VARCHAR(80)   NOT NULL,
	  subject             VARCHAR(80),
	  audience            VARCHAR(80),
	  expires             TIMESTAMP     NOT NULL,
	  jti                 VARCHAR(2000) NOT NULL
	);

	CREATE TABLE oauth_jwt (
	  client_id           VARCHAR(80)   NOT NULL,
	  subject             VARCHAR(80),
	  public_key          VARCHAR(2000) NOT NULL
	);

	CREATE TABLE oauth_public_keys (
	  client_id            VARCHAR(80),
	  public_key           VARCHAR(2000),
	  private_key          VARCHAR(2000),
	  encryption_algorithm VARCHAR(100) DEFAULT "RS256"
	);

	CREATE TABLE oauth_refresh_tokens (
	  refresh_token        VARCHAR(40)    NOT NULL COMMENT 'System generated refresh token',
	  client_id            VARCHAR(80)             COMMENT 'OAUTH_CLIENTS.CLIENT_ID',
	  user_id              VARCHAR(80)             COMMENT 'OAUTH_USERS.USER_ID',
	  expires              TIMESTAMP      NOT NULL COMMENT 'When the token becomes invalid',
	  scope                VARCHAR(4000)           COMMENT 'Space-delimited list scopes token can access',
	  PRIMARY KEY (refresh_token)
	);

	CREATE TABLE oauth_scopes (
	  scope                VARCHAR(80)    NOT NULL COMMENT 'Name of scope, without spaces',
	  is_default           BOOLEAN                 COMMENT 'True to grant scope',
	  PRIMARY KEY (scope)
	);

	CREATE TABLE oauth_users (
	  username            VARCHAR(80),
	  password            VARCHAR(80),
	  first_name          VARCHAR(80),
	  last_name           VARCHAR(80),
	  email               VARCHAR(80),
	  email_verified      BOOLEAN,
	  scope               VARCHAR(4000)
	);

### 2.2 Fill fields in database
### 2.2.1 Insert to table oauth_clients

SQL:

   INSERT INTO oauth_clients(client_id, client_secret, redirect_uri) VALUES('client_id', 'client_secret', 'http://web.skyvr.videoexpertsgroup.com/svcauth/bycode');


Please replace:

* client_id
* client_secret

### 2.2.2 Insert to oauth_public_keys

SQL:

    INSERT INTO oauth_public_keys(client_id, encryption_algorithm) VALUES('client_id', 'RS256');
    UPDATE oauth_public_keys SET public_key = LOAD_FILE('/var/www/pubkey.pem') WHERE client_id = 'client_id';
    UPDATE oauth_public_keys SET private_key = LOAD_FILE('/var/www/privkey.pem') WHERE client_id = 'client_id';

Please replace:

 * client_id (see "1.2 Generate client_id and secret")
 * /var/www/pubkey.pem to your full path public key (see "1.3 Generate private and public key")
 * /var/www/privkey.pem to your full path private key (see "1.3 Generate private and public key")

