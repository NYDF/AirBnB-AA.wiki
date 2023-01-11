## USER AUTHENTICATION
### POST '/user/new'

* Add new user(signup)
### POST '/session/new'

* Log In a User(login)
### POST '/api/session'


## Listing/Spot(CURD)
### GET'/api/spots'
* Return all of the spots.

### GET'/api/spots/spotId'
* Return single spot based on spotId.

### POST'/api/spots'
* Create new spot/lesting.

### PUT'/api/spots/spotId'
* Edit spot/lesting based on spotId.

### DELETE'/api/spots/spotId'
* Delete spot/lesting based on spotId.


## Booking/Reservation(CRD)
### GET'/api/spots/spotId/bookings'
* Return all of the bookings based on spotId.

### GET'/api/bookings/current'
* Return all bookings of current user.

### POST'/api/spots/spotId/bookings'
* Create new booking based on spotId.

### DELETE'/api/bookings/bookingId'
* Delete booking based on bookingId.


## Reviews(CRD)
### GET'/api/spots/spotId/reviews'
* Return all of the reviews based on spotId.

### GET'/api/reviews/current'
* Return all reviews of current user.

### POST'/api/spots/spotId/reviews'
* Create new revirew based on spotId.

### DELETE'/api/reviews/reviewId'
* Delete review based on reviewId.


## Images(CRD)

### POST'/api/spot-images/spotId/aws/images'
* Add new image to spot based on spotId using AWS.

### POST'/api/spot-images/spotId/images'
* Add new image to spot based on spotId.

### DELETE'/api/spot-images/imageId'
* Delete image based on ImageId.

