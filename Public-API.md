This document outlines the endpoints for a public API. While called "public", the creation of new applications may be restricted for some time to either internal projects (a mobile app) or partner integrations (their web or mobile app).

# Authentication

The process begins with the developer registering an application. This will generate a `client_id` and `client_secret` to begin the OAuth 2.0 workflow. A third parameter, `redirect_uri`, will be saved with the name of the application.

## Authorization Code

The first step is to retrieve the **Authorization Code** by going through the approval workflow.

```
GET https://www.myseatshare.com/oauth/authorization?client_id=YOUR_CLIENT_ID&redirect_uri=YOUR_REDIRECT_URI&response_type=code
```

You will be prompted to login and approve the application if you have not already. Afterward, this will return you to the `redirect_uri` with a `code` appended to it.

From that page, you will make a second call to get the **Access Token**

## Access Token

```
GET https://www.myseatshare.com/oauth/token?client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&code=RETURNED_CODE&grant_type=authorization_code&redirect_uri=YOUR_REDIRECT_URI
```

This will respond with JSON data similar to the below:

```json
{
 "access_token": "de6780bc506a0446309bd9362820ba8aed28aa506c71eedbe1c5c4f9dd350e54",
 "token_type": "bearer"
}
```

## Signing Requests

The `access_token` can now be used to sign requests against the API for a particular user context.

```
* Connected to www.myseatshare.com (74.207.226.100) port 443 (#0)
> GET /api/v1/some-endpoint HTTP/1.1
> Host: www.myseatshare.com
> Authorization: bearer de6780bc506a0446309bd9362820ba8aed28aa506c71eedbe1c5c4f9dd350e54;
```

# REST Endpoints

## User Information

* `GET /api/v1/users`
* `GET /api/v1/users?group_id=:id`
* `GET /api/v1/users/me`
* `PUT /api/v1/users/me`
* `GET /api/v1/users/:id`

## User Aliases

* `GET /api/v1/user_aliases`
* `GET /api/v1/user_aliases/:id`
* `PUT /api/v1/user_aliases/:id`
* `DELETE /api/v1/user_aliases/:id`

## Group Information

* `GET /api/v1/groups`
* `GET /api/v1/groups/:id`
* `PUT /api/v1/groups/:id`

## Event Information

* `GET /api/v1/events`
* `GET /api/v1/events?show=past`
* `GET /api/v1/events?group_id=:id`

## Ticket Information

* `GET /api/v1/tickets`
* `GET /api/v1/tickets?show=past`
* `GET /api/v1/tickets?group_id=:id`
* `GET /api/v1/tickets?event_id=:id`
* `GET /api/v1/ticket/:id`
* `PUT /api/v1/ticket/:id`
* `DELETE /api/v1/ticket/:id`