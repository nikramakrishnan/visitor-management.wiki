An access token is an opaque string that identifies a user, and can be used by the app to make API calls. The reply includes information about when the token will expire.  

A client needs to obtain an Access Token in order to request information and communicate with the server. This access token is issued upon a successful login by the user, and expires every 30 days, after which, the user must authenticate again.  

# Generating Access Tokens
## Request

To generate an app access token, you need to make a API call:  
```
POST /authcred.php
     ?username={username}
     &password={password}
     [&device-info={device-info}
     &debug]
```  

## Method URL
`/authcred.php` 

## Required Parameters  
name | type | description
---- | ---- | -----------
username | string | Username of the user
password | string | Password of the user


## Optional Parameters  
name | type | description
---- | ---- | -----------
device-info | string | Information of the device (Max length - 200)
debug | int | See below for valid values

### debug
**NOTE**: Will be only available in `Development` branch.
* 0 = Disable debug mode (default)
* 1 = Enable debug mode



