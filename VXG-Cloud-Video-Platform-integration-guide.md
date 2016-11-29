# VXG Cloud Video Platform Integration Guide

This guide contains short description for integration of your web-site (AccountProvider, AccP) with VXG Cloud Video Platform (ServiceProvider, SvcP).

Currently it covers only PHP-based AccPs.

## PHP Server Environment

First of all you need to ensure that following software is installed on your server:
* MySQL
* PHP
* Modules for PHP-MySQL
* Modules for PHP-PDO
* Apache2 with mod_php OR nginx and php5-fpm

## 1 Credentials generation
### 1.1 Admin channel's private key and certificate

Bash-commands:

	$ sudo mkdir -p /usr/share/accp/crt
	$ cd /usr/share/accp/crt
	$ sudo openssl genrsa -out admin.key 2048
	$ sudo openssl req -new -key admin.key -out admin.csr
	$ sudo openssl x509 -req -days 365 -in admin.csr -signkey admin.key -out admin.crt
	$ sudo chmod 665 -R ../crt

Where
* admin.key is your private key (keep it, it's required to establish secure connection);
* admin.crt is your public certificate (need send to us for registration).

This certificate/key pair will be used for communication between servers (AccP <--> SvcP) by secure Admin channel.

### 1.2 OIDC client_id and client_secret

Please generate random strings:

* client_id  (consists of 10 numbers)
* client secret (consists of 40 Latin chars or numbers)

For example:

	client_id = 8338669778
	client_secret = KZX6ndQsqGJk5W9ZW20h32sqmxOnLl5A79ikLviF

### 1.3 OIDC issuer

Your's web-site url with proto + /openid 
For example:

	issuer = "http://cnvrclient2.videoexpertsgroup.com/openid"

### 1.4 Vendor

Your Company Name by format in uppercase without spaces (max 10 characters)

*For example:*

	VXG
	VXG_DEV

### 1.5 OIDC key pair

Private key:

	$ cd /var/www/
	$ openssl genrsa -out privkey.pem 2048

Public key:

	$ cd /var/www/
	$ openssl rsa -in privkey.pem -pubout -out pubkey.pem

This keypair will be used in user authorization protocol (OIDC).

### 1.6 List of parameters for integration with Cloud Video Platform

You need to send us the following set of parameters describing your AccP: 
* client_id
* client_secret
* issuer
* vendor
* admin.crt
* Names of OpenID access points, in example: 
  -  token: http://your.accp/openid/token.php
  -  authorize: http://your.accp/openid/authorize.php
  -  userinfo: http://your.accp/openid/userinfo.php
  -  jwks: http://your.accp/openid/jwks.php


## 2 Authorization (OIDC)
### 2.1 New database tables

Please execute the following SQL file to create required set of DB tables: https://github.com/VideoExpertsGroup/oauth2-server-php/blob/develop/example/jwks/tables.sql

### 2.2 Fill fields in database
### 2.2.1 Insert into table oauth_clients

SQL:

     INSERT INTO oauth_clients(client_id, client_secret, redirect_uri) VALUES('client_id', 'client_secret', 'http://web.skyvr.videoexpertsgroup.com/svcauth/bycode');


Please replace with values for your AccP:

* client_id (see chapter 1.2)
* client_secret (see chapter 1.2)

### 2.2.2 Insert to oauth_public_keys

SQL:

    INSERT INTO oauth_public_keys(client_id, encryption_algorithm) VALUES('client_id', 'RS256');
    UPDATE oauth_public_keys SET public_key = LOAD_FILE('/var/www/pubkey.pem') WHERE client_id = 'client_id';
    UPDATE oauth_public_keys SET private_key = LOAD_FILE('/var/www/privkey.pem') WHERE client_id = 'client_id';

Please replace:

 * client_id (see chapter 1.2)
 * /var/www/pubkey.pem full path to your OIDC public key (see chapter 1.5)
 * /var/www/privkey.pem full path to your OIDC private key (see chapter 1.5)


## 3 OIDC Provider Library Usage
### 3.1 Download

You can get sources from https://github.com/VideoExpertsGroup/oauth2-server-php
The library has some modifications (extend by specification).

   $ git clone https://github.com/VideoExpertsGroup/oauth2-server-php.git /var/www/html/oauth2-server-php

### 3.2 Configuration

For correct work you need to correctly instanciate OIDC Provider library.

### 3.2.1 Include OAuth2 Autoloader and register

PHP:

	require_once(__DIR__.'/OAuth2/Autoloader.php');
	OAuth2\Autoloader::register();

### 3.2.2 Load config for database and generate dsn variable
This part is just an example. You may have different implementation.
PHP:

	require_once(__DIR__.'/../config.php');
	$dsn = 'mysql:dbname='.$config['db']['dbname'].';host='.$config['db']['host'];
	$username = $config['db']['username'];
	$password = $config['db']['userpass'];

### 3.2.3 Create Storage and Server

Please use $issuer value from "1.3 OIDC Issuer"

PHP:

	$storage = new OAuth2\Storage\Pdo(array('dsn' => $dsn, 'username' => $username, 'password' => $password));
	$issuer = 'http://your_accp/openid';
	$server = new OAuth2\Server($storage, array(
		'use_openid_connect' => true,
		'allow_implicit' => true,
		'issuer' => $issuer,
	));

### 3.2.4 Create scope and other important configures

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
	// from "3.2 Configuration"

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
	// from "3.2 Configuration"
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

                    $user_id = 'test'; // // TODO: userid must be unique and must be got from database

                    // Example of empty struct, in future it must be fill from database
                    $acls = array();
                    $acls[] = array(
                        'S' => 'Camera.UUID',
                        'F' => array(),
                        'O' => 'Camera',
                        'P' => array()
                    );
                    $acls[] = array(
                        'S' => 'Camera.UUID',
                        'F' => array(),
                        'O' => 'Clip',
                        'P' => array()
                    );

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
                echo "Not authorized";
		showpageAuthorize(); // if user do not authorized
		return;
	}

### 3.6 Access point “/openid/userinfo.php”

PHP:

	// TODO HERE Please create $server
	// from "3.2 Configuration"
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

	$response = array(
		'name' => 'test',
		'given_name' => '',
		'family_name' => '',
		'sub' => $user_id,
		'nickname' => '',
		'preferred_username' => '',
		'profile' => '',
		'picture' => '',
		'website' => '',
		'gender' => '',
		'birthdate' => '',
		'zoneinfo' => '',
		'locale' => 'en',
		'updated_at' => '',
		'email' => 'some@mail.mail',
		'email_verified' => true,
		'phone_number' => '',
		'phone_number_verified' => '',
		'address' => array(
			'formatted' => '',
			'street_address' => '',
			'locality' => '',
			'region' => '',
			'postal_code' => '',
			'country' => 'Earth',
		)
	);
	header('Content-Type: application/json');
	echo(json_encode($response));

Please ensure `sub` equals to `$extendIdToken['svc_access']['account'];` from "3.5 Access point "/openid/authorize.php""

## 4 Login
### 4.1 Web login

User must login to AccP and accept cookies from server.

After that you can login to SvcP using following link:

`http://web.skyvr.videoexpertsgroup.com/svcauth/init?iss=http://your_accp/openid&vendor=YOUR_VENDOR&uatype=web`

Please replace:
* ‘your_accp’ to your host
* ‘YOUR_VENDOR’ to your really vendor

Or in case if you have your own web-app working directly with SvcP API, please use "redirect" parameter:

`http://web.skyvr.videoexpertsgroup.com/svcauth/init?iss=http://your_accp/openid&vendor=YOUR_VENDOR&uatype=web&redirect=http://your_accp/vmmanager/`

Please replace:
* ‘your_accp’ to your host
* ‘YOUR_VENDOR’ to your really vendor
* 'http://your_accp/vmmanager/’  - redirect link after success authorization on svcp

### 4.2 App login

User must login to AccP and accept cookies from server.
After that you can login to SvcP using following link:

http://web.skyvr.videoexpertsgroup.com/svcauth/init?iss=http://your_accp/openid&vendor=YOUR_VENDOR&uatype=app

Response will contain SvcP API token in JSON format, for example:

JSON:

	{
		"token":"api.673so218sp1or71pz9z3j7e2f3afa7ma.1479715844.rzdY2GnVvtuh7fFEaPgrXr9Z3QA",
		"expire":"2016-11-21T08:10:44",
		"type":"api"
	}

## 5 Secure Admin channel

`https://web.skyvr.videoexpertsgroup.com:9000/`

Example code for requests:

	class CloudAdminChannel{

		protected $cloud_admin_sslcert_path = "/usr/share/accp/admin.crt";
		protected $cloud_admin_sslkey_path = "/usr/share/accp/admin";
		protected $cloud_admin_url = "https://web.skyvr.videoexpertsgroup.com:9000/";
		
		protected function isJson($string) {
			json_decode($string);
			return (json_last_error() == JSON_ERROR_NONE);
		}
		
		protected function makeRequest_GET($url_path){
			// ini_set('display_errors',1);
			// error_reporting(E_ALL);
			$url = $this->cloud_admin_url.$url_path;
			$curl = curl_init();
			curl_setopt_array($curl, array(
				CURLOPT_URL => $url,
				CURLOPT_RETURNTRANSFER => '1',
				CURLOPT_SSL_VERIFYPEER => false,
				CURLOPT_SSL_VERIFYHOST => false,
				CURLOPT_SSLCERT => $this->cloud_admin_sslcert_path,
				CURLOPT_SSLKEY => $this->cloud_admin_sslkey_path,
			));
			$response = curl_exec($curl);
			$info = curl_getinfo($curl);
			if($response == '' || !$this->isJson($response)){
				$curl_error = curl_error($curl);
				$error = '[makeRequest_GET] Error: "'.$curl_error.'" - Code: '.curl_errno($curl).' Http Code: '.$info['http_code'];
				error_log($url);
				error_log($error);
				return '('.$info['http_code'].') '.$curl_error.' Response: '.$response;
			}
			curl_close($curl);
			$result = json_decode($response, true);
			return $result['objects'];
		}

		protected function makeRequest_DELETE($url_path, &$error){
			// ini_set('display_errors',1);
			// error_reporting(E_ALL);
			$url = $this->cloud_admin_url.$url_path;
			$curl = curl_init();
			curl_setopt_array($curl, array(
				CURLOPT_URL => $url,
				CURLOPT_CUSTOMREQUEST => 'DELETE',
				CURLOPT_RETURNTRANSFER => '1',
				CURLOPT_SSL_VERIFYPEER => false,
				CURLOPT_SSL_VERIFYHOST => false,
				CURLOPT_SSLCERT => $this->cloud_admin_sslcert_path,
				CURLOPT_SSLKEY => $this->cloud_admin_sslkey_path,
			));
			$response = curl_exec($curl);
			$info = curl_getinfo($curl);
			$http_code = $info['http_code'];
			if($http_code != 204){
				$error = $http_code;
				if($http_code == 404){
					$error .= ": Not found";
				}
				curl_close($curl);
				return false;
			}
			curl_close($curl);
			return true;
		}
		
		protected function makeRequest_POST($url_path, $data){
			// ini_set('display_errors',1);
			// error_reporting(E_ALL);
			$curl = curl_init();
			$url = $this->data['cloud_admin_url'].$url_path;
			$data_string = json_encode($data);
			curl_setopt_array($curl, array(
				CURLOPT_URL => $url,
				CURLOPT_CUSTOMREQUEST => 'POST',
				CURLOPT_POST => true,
				CURLOPT_POSTFIELDS => $data_string,
				CURLOPT_HTTPHEADER => array('Content-Type: application/json', 'Content-Length: ' . strlen($data_string)),
				// CURLOPT_VERBOSE => true,
				CURLOPT_RETURNTRANSFER => '1',
				CURLOPT_SSL_VERIFYPEER => false,
				CURLOPT_SSL_VERIFYHOST => false,
				CURLOPT_SSLCERT => $this->cloud_admin_sslcert_path,
				CURLOPT_SSLKEY => $this->cloud_admin_sslkey_path,
			));
			$response = curl_exec($curl);
			if($response == ''){
				error_log('[makeRequest_POST] Error: "' . curl_error($curl) . '" - Code: ' . curl_errno($curl));
				return null;
			}
			curl_close($curl);
			return json_decode($response, true);
		}
		
		protected function makeRequest_PUT($url_path, $data){
			// ini_set('display_errors',1);
			// error_reporting(E_ALL);
			$curl = curl_init();
			$url = $this->data['cloud_admin_url'].$url_path;
			$data_string = json_encode($data);
			curl_setopt_array($curl, array(
				CURLOPT_URL => $url,
				CURLOPT_CUSTOMREQUEST => 'PUT',
				CURLOPT_POST => true,
				CURLOPT_POSTFIELDS => $data_string,
				CURLOPT_HTTPHEADER => array('Content-Type: application/json', 'Content-Length: ' . strlen($data_string)),
				CURLOPT_RETURNTRANSFER => '1',
				CURLOPT_SSL_VERIFYPEER => false,
				CURLOPT_SSL_VERIFYHOST => false,
				CURLOPT_SSLCERT => $this->cloud_admin_sslcert_path,
				CURLOPT_SSLKEY => $this->cloud_admin_sslkey_path,
			));
			
			$response = curl_exec($curl);
			$info = curl_getinfo($curl);
			$http_code = $info['http_code'];
			if($response == ''){
				error_log('[makeRequest_PUT] Error: "' . curl_error($curl) . '" - Code: ' . curl_errno($curl).' Response: '.$response);
				return null;
			}
			curl_close($curl);
			return json_decode($response, true);
		}
		
	}

## 6 Possible problems and solutions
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
