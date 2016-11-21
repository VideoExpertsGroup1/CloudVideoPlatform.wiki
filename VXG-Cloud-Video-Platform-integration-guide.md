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

This's keys will be used in communication between servers (accp <--> svcp) by admin channel

### 1.2 Generate client_id and secret

* client_id  (10 numbers)
* client secret (40 chars)

For example:

	client_id = 8338669778
	client_secret = KZX6ndQsqGJk5W9ZW20h32sqmxOnLl5A79ikLviF

### 1.3 Where get issuer and vendor
### 1.3.1 Issuer

Your's web-site url + /openid 
For example:

	issuer = "http://cnvrclient2.videoexpertsgroup.com/openid"

### 1.3.2 Vendor

Your Company Name by format in uppercase without spaces (max 10 characters)

*For example:*

	VXG
	VXG_DEV

### 1.4 Generate private and public key

Private key:

	$ cd /var/www/
	$ openssl genrsa -out privkey.pem 2048

Public key:

	$ cd /var/www/
	$ openssl rsa -in privkey.pem -pubout -out pubkey.pem

It will be used in authorization protocol (OAuth2).

### 1.5 List of parameters for integration with Cloud Video Platform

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
 * /var/www/pubkey.pem to your full path public key (see "1.4 Generate private and public key")
 * /var/www/privkey.pem to your full path private key (see "1.4 Generate private and public key")


## 3 Openid + OAuth2
### 3.1 Download library openid

If not installed git:

   $ sudo apt-get install git-core

You can got sources from https://github.com/VideoExpertsGroup/oauth2-server-php
This is library has some modifications (extend by specification)

   $ git clone https://github.com/VideoExpertsGroup/oauth2-server-php.git /var/www/html/oauth2-server-php

### 3.2 How configure instance of oauth2 library

For correct work you need correct create and configure oauth2 instance.

### 3.2.1 Include OAuth2 Autoloader and register

PHP:

	require_once(__DIR__.'/OAuth2/Autoloader.php');
	OAuth2\Autoloader::register();

### 3.2.2 Load config for database and ganerate dsn variable
This part just example. You can have different implementation
PHP:

	require_once(__DIR__.'/../config.php');
	$dsn = 'mysql:dbname='.$config['db']['dbname'].';host='.$config['db']['host'];
	$username = $config['db']['username'];
	$password = $config['db']['userpass'];

### 2.2.3 Create Storage and Server

Please use $issuer value from "1.3.1 Issuer"

PHP:

	$storage = new OAuth2\Storage\Pdo(array('dsn' => $dsn, 'username' => $username, 'password' => $password));
	$issuer = 'http://your_accp/openid';
	$server = new OAuth2\Server($storage, array(
		'use_openid_connect' => true,
		'allow_implicit' => true,
		'issuer' => $issuer,
	));

### 2.2.4 Create scope and other important configures

PHP:

	$scope = new OAuth2\Scope(array(
	  'supported_scopes' => array('profile', 'openid', 'preferred_username', 'email')
	));

	$server->setScopeUtil($scope);

	$server->addGrantType(new OAuth2\GrantType\ClientCredentials($storage));
	$server->addGrantType(new OAuth2\OpenID\GrantType\AuthorizationCode($storage));

### 3.3 Access point “/openid/token.php”

PHP:

	// TODO HERE Please create $server
	// from “2.2 How configure instance of oauth2 library”

	// Handle a request for an OAuth2.0 Access Token
	// and send the response to the client
	$response = $server->handleTokenRequest(OAuth2\Request::createFromGlobals());
	$header = sprintf('HTTP/%s %s %s', $response->version, $response->getStatusCode(), $response->getStatusText());
	header($header);
	header('Content-Type: application/json');
	echo($response->getResponseBody('json'));

### 3.4 Access point “/openid/jwks.php”

PHP:

	include_once('../config.php');

	$response = array(
		"keys" => array(),
	);

	$conn = new PDO('mysql:host='.$config['db']['host'].';dbname='.$config['db']['dbname'].';charset=utf8',
		$config['db']['username'],
		$config['db']['userpass']);

	$query = 'SELECT * FROM oauth_public_keys LIMIT 0,1';
	$stmt = $conn->prepare($query);
	$stmt->execute();

	if ($row = $stmt->fetch()) {
		$pub_key = openssl_pkey_get_public($row['public_key']);
		$keyData = openssl_pkey_get_details($pub_key);
		$response['keys'][] = array(
			"kty" => "RSA",
			"n" => base64_encode($keyData["rsa"]["n"]),
			"e" => base64_encode($keyData["rsa"]["e"]),
			"kid" => "1"
		);
	}

	header('Content-Type: application/json');
	error_log(json_encode($response));
	echo(json_encode($response));

### 3.5 Access point “/openid/authorize.php”

PHP:

	// TODO HERE Please create $server
	// from “2.2 How configure instance of oauth2 library”
	include_once('../config.php');

	$request = OAuth2\Request::createFromGlobals();
	$response = new OAuth2\Response();

	// validate the authorize request
	if (!$server->validateAuthorizeRequest($request, $response)) {
		error_log('authorize Not valid request');
		header(sprintf('HTTP/%s %s %s', $response->version, $response->getStatusCode(), $response->getStatusText()));
		header('Content-Type: application/json');
		echo($response->getResponseBody('json'));
		return;
	}

	$is_authorized = isset($_COOKIE['sessionid']);
	$user_id = -1;

	if($is_authorized){
		$token = $_COOKIE['sessionid'];
		$conn = new PDO('mysql:host='.$config['db']['host'].';dbname='.$config['db']['dbname'].';charset=utf8',
				$config['db']['username'],
				$config['db']['userpass']);
		$query = 'SELECT * FROM users_tokens WHERE token = ? and status = "active"';
		$stmt = $conn->prepare($query);
		$stmt->execute(array($token));
		if ($row = $stmt->fetch()) {
			$user_id = $row['userid'];
			$data = json_decode($row['data'], true);
			if(isset($data['acls'])){
				$acls = $data['acls'];
				$extendIdToken = array(
					'svc_access' => array(
						'account' => $user_id,
						'admin' => true,
						'acl' => $acls
					)
				);
				$server->handleAuthorizeRequest($request, $response, $is_authorized, $user_id, $extendIdToken);
				header('Location: '.$response->getHttpHeader('Location'));	
			}else{
				showpageAuthorize();
				return;
			}
		}else{
			showpageAuthorize();
			return;
		}
	}else{
		showpageAuthorize(); // if user do not authorized
		return;
	}

### 3.6 Access point “/openid/userinfo.php”

PHP:

	// TODO HERE Please create $server
	// from “2.2 How configure instance of oauth2 library”
	include_once('../config.php');

	$request = OAuth2\Request::createFromGlobals();
	$response = new OAuth2\Response();

	$token = $server->getAccessTokenData(OAuth2\Request::createFromGlobals());
	if($token == null){
		error_log('userinfo token is null');
		header(sprintf('HTTP/%s %s %s', 1, 404, 'NOT FOUND'));
		header('Content-Type: application/json');
		echo(json_encode(array('error' => 'Not found token')));
		return;
	}

	$user_id = $token['user_id'];

	$conn = new PDO('mysql:host='.$config['db']['host'].';dbname='.$config['db']['dbname'].';charset=utf8',
		$config['db']['username'],
		$config['db']['userpass']);
				
	$query = 'SELECT * FROM users WHERE id = ?'; // from your table
	$stmt = $conn->prepare($query);
	$stmt->execute(array($user_id));

	if ($row = $stmt->fetch()) {
		$response = array(
			'name' => $row['username'],
			'given_name' => '', //$user['FirstName'],
			'family_name' => '', // $user['LastName'],
			'sub' => $row['id'],
			'nickname' => '',
			'preferred_username' => '', // $user['FirstName'].' '.$user['LastName'],
			'profile' => '',
			'picture' => '',
			'website' => '',
			'gender' => '',
			'birthdate' => '',
			'zoneinfo' => '',
			'locale' => 'en',
			'updated_at' => $row['dt_create'],
			'email' => 'some@mail.mail', // $user['email_id'],
			'email_verified' => true, // true,
			'phone_number' => '', //$row['mobile_no'],
			'phone_number_verified' => '',
			'address' => array(
					'formatted' => '', //$row['address'],
					'street_address' => '', //$row['address2'],
					'locality' => '', //$row['city'],
					'region' => '', //$row['state'],
					'postal_code' => '', // $row['zipcode'],
					'country' => 'Earth',
			)
		);
		header('Content-Type: application/json');
		echo(json_encode($response));
	}

Please  `sub` must be equals to `$extendIdToken['svc_access']['account'];` "3.5 Access point "/openid/authorize.php""

## 4 Login
### 4.1 Web login

User must login to accp and accept cookies from server.

After you can login to svcp use link:

`http://web.skyvr.videoexpertsgroup.com/svcauth/init?iss=http://your_accp/openid&vendor=YOUR_VENDOR&uatype=web`

Please replace:
* ‘your_accp’ to your host
* ‘YOUR_VENDOR’ to your really vendor

Or if you have web-app for work with svcp-api, please use parameter redirect 

`http://web.skyvr.videoexpertsgroup.com/svcauth/init?iss=http://your_accp/openid&vendor=YOUR_VENDOR&uatype=web&redirect=http://your_accp/vmmanager/`

Please replace:
* ‘your_accp’ to your host
* ‘YOUR_VENDOR’ to your really vendor
* 'http://your_accp/vmmanager/’  - redirect link after success authorization on svcp

### 4.2 App login

User must login to accp and accept cookies from server.
After you can login to svcp use link:

http://web.skyvr.videoexpertsgroup.com/svcauth/init?iss=http://your_accp/openid&vendor=YOUR_VENDOR&uatype=app

Result is json with svcp token, for example format:

JSON:

	{
		"token":"api.673so218sp1or71pz9z3j7e2f3afa7ma.1479715844.rzdY2GnVvtuh7fFEaPgrXr9Z3QA",
		"expire":"2016-11-21T08:10:44",
		"type":"api"
	}

## 5 Admin’s channel

`http://web.skyvr.videoexpertsgroup.com:9000/`

TODO

## 6 Possible problems and theirs solution
### 6.1 Deny header ‘Authorization’

Must be allow header 'Authorization' in requests to /openid/*

Add line to file '.htaccess':

    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

### 6.2 Start synchronization by cron

Add new job to list. Open crontab editor (usually console editor vim):
Commands (bash):

    $ sudo crontab -e

Please write new line (it means every minute will be executing curl):

    *  * *  *  * curl --silent 'http://your_accp/svcp/sync_camera'

Save and quit

### 6.3 Timezones

 Helpful link:  https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
