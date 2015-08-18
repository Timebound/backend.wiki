# Timebound API
**WORK IN PROGRESS**

version: *v1*

## Working with API

### Authentication
Timbound API user authentication is Token-based.

To authenticate user, the token key should be included in the Authorization HTTP header. The key should be prefixed by the string literal "Token", with whitespace separating the two strings. For example:

`Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b`

There is only one way to get an authorization token - get it at registration.

Every request to this api must be authenticated, except marked with *[NOT-AUTHED]* tag.

### Making request
Timebound REST API provide access to resources via URI paths. The response format is JSON. Your requests will be the standard HTTP methods like GET, PUT, PATCH, POST and DELETE.

URIs for the API resource have the following structure: https://__timebound_host_name__/api/__api_version__/__resource_name__

## User Registration

### POST /user/register/ [NOT-AUTHED]
Create new user.

##### Request data
Empty

##### Response data
* **auth-token** *string* Token that app must use for every authenticated request

## User Preferences

### User Preferences Data Structure
* **language** *string* User language code, choices are *en* and *ru*. Default *en*
* **notification-level** *NotificationLevel* Default is *important*
* **mute-notifications-during** *TimeInterval* Notifications will not been pushed until this time
* **timezone** *string* Name of user's timezone in TZ-databse notation. Default *Europe/London*

### PUT or PATCH /user/prefereneces/
Change user preferences.

##### Request data
All (for *PUT* request) or any part (for *PATCH* request) of *User Preferences Data Structure*

#### GET /user/prefereneces/
Retrieve user preferences

##### Response data
*User Preferences Data Structure*

## User Device

Represents user's mobile phone for push notifications.
GCMDevice for Android, APNSDevice for iOS. Both have same data structure.

### Device Data Structure
* **device_id** *string* *optional* A UUID for the device obtained from Android/iOS APIs
* **registration_id** *string* *required* The GCM registration id or the APNS token for the device

### POST /user/device/gcmdevice

Add Android device

##### Request data
**Device Data Structure**

### POST /user/device/apnsdevice

Add iOS device

##### Request data
**Device Data Structure**

## Event

### Event Data Structure
* **uri** *string* URI of this resource
* **id** *string* Unique identifier
* **title** *string*
* **description** *RichText*
* **background-image** *Image*
* **share-url** *string* URL for social sharing
* **duration** *TimeInterval* Duration of event
* **start-datetime** *DateTime* Date when the event began
* **end-datetime** *DateTime* Date when the event is over
* **is_subscribed** *bool* Is user subscribed to this event

### GET /event/
List all available events

#### Response data
List of *Event Data Structure*

### GET /event/{id}/
Get one Event

#### Response data
*Event Data Structure*

## Event Subscription
Manage user event subscriptions

### Event Subscription Data Structure
* **progress** *integer* *readonly* Duration of user progress of current event in seconds
* **current-datetime** *DateTime* *readonly* User's time in event
* **notification-level** *NotificationLevel* Default is *important*


### POST /event/{id}/subscription/
Subscribe user to the event

##### Request data
*Event Subscription Data Structure*

### PUT or PATCH /event/{id}/subscription/
Change user subscription settings

##### Request data
*Event Subscription Data Structure* or it's part (for PATCH request)

### DELETE /event/{id}/subscription/
Unsubscribe user from this event

## Event Update

Part of event

### Event Update Data Structure
* **uri** *string* URI of this resource
* **id** *string* Unique identifier
* **text** *RichText*
* **share-url** *string* URL for social sharing
* **datetime** *DateTime* Date and time when the event occurred
* **media** *List of EventMedia* images, video etc

### GET /event/{id}/updates/
List all event updates, that are available for user at current time.

#### Response data
List of *Event Update Data Structure* in chronological order or empty list if user is not has been subscribed for this event

## Data Types

### Image
Represents image, that can be resized

#### Image Data Structure
* **url** *string* URL of original image file
* **originam_width** *integer*
* **originam_height** *integer*

#### Resizing
Resizing is done by adding GET attributes to *url*
For example, url is http://host/image.jpg
##### Fit
Fit image inside box with width W and height H: `http://host/image.jpg?fit=WxH`
##### Crop
Fit and crop image inside box with width W and height H: `http://host/image.jpg?crop=WxH`

### EventMedia
Represents media element of Event Update

#### EventMedia Data Structure
* **media_type** *string* Type of media, currently supported only *Image*
* **media** *Image* media, currently supported only *Image*
* **description** *string* short description of this media

### DateTime
String of date and time in ISO 8601 format, eg `2013-01-29T12:34:56.000000Z`

### TimeInterval
Interval of time in number of seconds, integer

### NotificationLevel
Represents level of push-notification

String with one of this values *none*, *important* and *all*

### RichText
TODO
