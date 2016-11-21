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

	$ cd ~
	$ openssl genrsa -out privkey.pem 2048

Public key:

	$ cd ~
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
