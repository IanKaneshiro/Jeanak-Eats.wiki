## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "errors": {
        "unauthorized": "Unauthorized"
     }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "address": "555 Disney Lane",
        "phoneNumber": "555 555-5555",
        "city": "San Francisco",
        "state": "California",
        "imageUrl": "https://images.pexels.com/photos/918327/pexels-photo-918327.jpeg",
        "country": "United States of America",
      }
    
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
    {
     "errors": {
         "credential": "Invalid credentials",
         "password": "Invalid password"
     }
    }
   ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
       "errors": {
          "credential: This field is required.",
          "password : This field is required."
       }
     }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "address": "555 Disney Lane",  
      "city": "San Francisco",
      "state": "California",
      "image_url": "https://images.pexels.com/photos/918327/pexels-photo-918327.jpeg",
      "country": "United States of America",
      "phone_number": 5535555555,
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "address": "555 Disney Lane",
      "city": "San Francisco",
      "country": "United States of America",
      "email": "john.smith@gmail.com",
      "firstName": "John",
      "id": 9,
      "imageUrl": "https://images.pexels.com/photos/918327/pexels-photo-918327.jpeg",
      "lastName": "Smith",
      "phoneNumber": "5535555555",
      "state": "California"
     }
    ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
         "email" : "Email address is already in use.",
         "phone_number" : "Phone number already in use."
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "first_name": "This field is required",
        "last_name": "This field is required",
        "email": "This field is required",
        "phone_number": "This field is required",
        "password": "This field is required"
      }
    }
    ```

## RESTAURANTS

### Get all restaurants 

Returns all the restaurants. 

* Require Authentication: false
* Request
  * Method: GET
  * URL:/api/restaurants 
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Restaurants ": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "McDonald's",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
          "cuisine": "fast-food, American" 
          "dietary": "Vegetarian",
          "priceRange": "$",
          "opensAt": "6:00am",
          "closesAt": "10:00pm",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
          "avgRating": 5 
        }
      ]
    }
    ```

### Get all restaurants owned by the Current User

Returns all the restaurants owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/me/restaurants
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Restaurants": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "McDonald's",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
          "cuisine": "fast-food, American" 
          "dietary": "Vegetarian",
          "priceRange": "$",
          "opensAt": "6:00am",
          "closesAt": "10:00pm",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
          "avgRating": 5,
        }
      ]
    }
    ```

### Get details of a restaurant from an id

Returns the details of a restaurant specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "id": 1,
      "ownerId": 1,
      "name": "McDonald's",
      "address": "609 Market St",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
      "cuisine": "fast-food, American" 
      "dietary": "Vegetarian",
      "priceRange": "$",
      "opensAt": "6:00am",
      "closesAt": "10:00pm",
      "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
      "avgRating": 5,
      "numRatings": 10,
      "MenuItems": [
        {
          "id": 1,
          "restuarantId": 1
          "name": "Cheeseburger"
          "description": "Cheeseburger is topped with a tangy pickle, chopped onions, ketchup, mustard, and a slice of melty American cheese."
          "price": 3.20
          "category": "Burger"
          "dietary": ""
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202006_0003_Cheeseburger_StraightBun_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        },
        {
          "id": 2,
          "restuarantId": 1,
          "name": "World Famous Fries",
          "description": "These epic fries are crispy and golden on the outside and fluffy on the inside.",
          "price": 4.10,
          "category": "Sides",
          "dietary": "",
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202002_8932_MediumFries_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        }
      ],
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Restaurant couldn't be found"
    }
    ```

### Create a Restaurant

Creates and returns a new restaurant.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants/create
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "McDonald's",
      "address": "609 Market St",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
      "cuisine": "fast-food, American" 
      "dietary": "Vegetarian",
      "priceRange": "$",
      "opensAt": "6:00am",
      "closesAt": "10:00pm",
      "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "ownerId": 1,
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "name": "McDonald's",
          "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
          "cuisine": "fast-food, American" 
          "dietary": "Vegetarian",
          "priceRange": "$",
          "opensAt": "6:00am",
          "closesAt": "10:00pm",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "This field is required",
        "address": "This field is required",
        "city": "This field is required",
        "state": "This field is required",
        "country": "This field is required",
        "cuisine": "This field is required",
        "opensAt": "This field is required", 
        "closesAt": "This field is required",
        "priceRange": "This field is required"
      }
    }
    ```

### Edit a Restaurant

Updates and returns an existing restaurant.

* Require Authentication: true
* Require proper authorization: Restaurant must belong to the current user
* Request
  * Method: PUT  --- updates the entire resource
  * URL: /api/restaurants/:restaurantId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "name": "McDonald's",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
          "cuisine": "fast-food, American" 
          "dietary": "Vegetarian",
          "priceRange": "$",
          "opensAt": "6:00am",
          "closesAt": "10:00pm",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
          "avgRating": 5
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "ownerId": 1,
          "name": "McDonald's",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the golden arches, McDonald's serves burgers, fries, fun, and more!",
          "cuisine": "fast-food, American" 
          "dietary": "Vegetarian",
          "priceRange": "$",
          "opensAt": "6:00am",
          "closesAt": "10:00pm",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "errors": {
        "name": "This field is required",
        "address": "This field is required",
        "city": "This field is required",
        "state": "This field is required",
        "country": "This field is required",
        "cuisine": "This field is required",
        "opensAt": "This field is required", 
        "closesAt": "This field is required",
        "priceRange": "This field is required"
      }
    }
    ```

* Error response: Couldn't find a Restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Restaurant couldn't be found"
    }
    ```

### Delete a Restaurant

Deletes an existing restaurant.

* Require Authentication: true
* Require proper authorization: Restaurant must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/restaurants/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a Restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Restaurant couldn't be found"
    }
    ```

## REVIEWS


### Get all Reviews by a Restaurant's id

Returns all the reviews that belong to a restaurant specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:restaurantId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
         {
          "id": 1,
          "userId": 1,
          "restaurantId": 1,
          "review": "The best fries around!",
          "rating": 5,
          "createdAt" 2021-11-19,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith",
          },
        }
      ]
    }
    ```

* Error response: Couldn't find a Restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Restaurant couldn't be found",
    }
    ```

### Create a Review for a Restaurant based on the Restaurant's id

Create and return a new review for a Restaurant specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: api/restaurants/:restaurantId/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "The McChicken I ordered really hit the spot",
      "rating": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "restaurantId": 1,
      "review": "The McChicken I ordered really hit the spot",
      "rating": 5,
      "createdAt": 2021-11-11
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "Review": "This field is required",
        "Rating": "This field is required",
      }
    }
    ```

* Error response: Couldn't find a Restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Restaurant couldn't be found",
    }
    ```

* Error response: Review from the current user already exists for the Restaurant
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this restaurant",
    }
    ```

### Update Review for a Restaurant based on the Reviews id

Update and return a review for a Restaurant specified by Review id.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: api/reviews/:reviewId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "The McChicken I ordered really hit the spot",
      "rating": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "restaurantId": 1,
      "review": "The McChicken I ordered really hit the spot",
      "rating": 5,
      "createdAt": 2021-11-11
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "Review: This field is required",
        "Rating: This field is required",
      ]
    }
    ```


* Error response: User can only update reviews they created
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You can only update reviews you created",
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
    }
    ```

* Error response: Review must belong to current user
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review must belong to current user",
    }
    ```

## MenuItems

### Get all MenuItems for a Restaurant by restaurantId

* Require Authentication: false
* Request
  * Method: GET
  * URL:/api/restaurants/:restaurantId/menuItems 
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    "MenuItems": [
        {
          "id": 1,
          "restuarantId": 1,
          "name": "Cheeseburger",
          "description": "Cheeseburger is topped with a tangy pickle, chopped onions, ketchup, mustard, and a slice of melty American cheese.",
          "price": 3.20,
          "category": "Burger",
          "dietary": "",
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202006_0003_Cheeseburger_StraightBun_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        },
        {
          "id": 2,
          "restuarantId": 1,
          "name": "World Famous Fries",
          "description": "These epic fries are crispy and golden on the outside and fluffy on the inside.",
          "price": 4.10,
          "category": "Sides",
          "dietary": "",
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202002_8932_MediumFries_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        }
      ],
    ```

### Get details of a menuItem from an id

Returns the details of a menuItem specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/menuItems/:menuItemId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "id": 1,
      "restaurantId": 1,
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "category": "Chicken and Fish Sandwiches",
      "dietary": "",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Error response: Couldn't find a menuItem with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Menu Item couldn't be found"
    }
    ```

### Create a MenuItem for a Restaurant based on Restaurant Id

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants/:restaurantId/menuItems
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "category": "Chicken and Fish Sandwiches",
      "dietary": "",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "restaurantId": 1,
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "category": "Chicken and Fish Sandwiches",
      "dietary": "",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "This field is required",
        "description": "This field is required",
        "price": "This field is required",
        "category": "This field is required",
      }
    }
    ```

* Error response: Couldn't find a Restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Restaurant couldn't be found"
    }
    ```

* Error response: Cannot add menu items to restaurant you do not own
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cannot add menu items to restaurant you do not own"
    }
    ```

### Update a MenuItem by menuItemId

* Request
  * Method: PUT
  * URL:/api/menuItems/:menuItemId 
  * Body: 

    ```json
     {
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "category": "Chicken and Fish Sandwiches",
      "dietary": "",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "restaurantId": 1,
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "category": "Chicken and Fish Sandwiches",
      "dietary": "",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "This field is required",
        "description": "This field is required",
        "price": "This field is required",
        "category": "This field is required",
      }
    }

* Error response: Cannot edit items you did not create
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cannot edit items you did not create"
    }
    ```

### Delete a MenuItem by menuItemId

* Require Authentication: true
* Require proper authorization: MenuItem must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/menuItems/:menuItemId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a menuItem with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Menu Item couldn't be found"
    }
    ```
* Error response: Cannot delete items you did not create
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cannot delete items you did not create"
    }
    ```