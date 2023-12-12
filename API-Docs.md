### User authentication/authorization
#### All endpoints that require a site visitor to be logged in:
- Request: Endpoints that require user authentication
  - Status Code: `401`
  - Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
      "message": "Authentication required"
  }
  ```

#### All endpoints that require authentication and the current user does not have the correct role(s) or permission(s):
- Request: Endpoints that require user authorization
  - Status Code: `403`
  - Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
      "message": "Forbidden"
  }
  ```

### Get The Current User
#### Returns information about the current user logged in:
- Require Authentication: True
- Request:
  - Method: `GET`
  - URL: /current
  - Body: *none*
- Successful Response: When there is a logged in user
  -  Status Code: `200`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    User: {
      id: 1,
      firstName: "Eve",
      lastName: "Rivera",
      email: "everivera@gmail.com",
      username: "erivera"
    }
  }
  ```
- Successful Response: There is no logged in user
  -  Status Code: `200`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "user": "null"
  }
  ```

### Log In
#### Logs in a current user with valid credentials and returns the current user's information.
- Require Authentication: False
- Request:
  - Method: `POST`
  - URL: /login
  - Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "credential": "everivera@gmail.com",
    "password": "itsasecret"
  }
  ```
- Successful Response: A site visitor logged in successfully
  -  Status Code: `200`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    User: {
      id: 1,
      firstName: "Eve",
      lastName: "Rivera",
      email: "everivera@gmail.com",
      username: "erivera"
    }
  }
  ```
- Error Response: Invalid credentials
  -  Status Code: `401`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "Invalid credentials"
  }
  ```
- Error Response: Body validation errors
  -  Status Code: `400`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "Bad request",
    "errors": {
      "credential": "Email or username is required",
      "password": "Password is required"
    }
  }
  ```

### Sign Up
#### Creates a new user, logs them in as the current user, and returns the current user's information.
- Require Authentication: False
- Request:
  - Method: `POST`
  - URL: /signup
  - Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "firstName": "Caleb",
    "lastName": "Klein",
    "email": "calebklein@gmail.com
    "username": "not_calvin_klein"
    "password": "cannottellyou123"
    "profile_image": "caleb_profilepic.jpeg"
    "skin_type": "Oily, Acne-prone"
  }
  ```
- Successful Response: Account creation was successful.
  -  Status Code: `200`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    User: {
      id: 2,
      firstName: "Caleb",
      lastName: "Klein",
      email: "calebklein@gmail.com",
      username: "not_calvin_klein"
    }
  }
  ```
- Error Response: User already exists with the specified email
  -  Status Code: `500`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "User already exists",
    "errors": {
      "email": "A user with that email already exists"
    }
  }
  ```
- Error Response: User already exists with the specified username
  -  Status Code: `500`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "User already exists",
    "errors": {
      "username": "A user with that username already exists"
    }
  }
  ```
- Error Response: Body validation errors
  -  Status Code: `400`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    "message": "Bad request",
    "errors": {
      "email": "Invalid email",
      "username": "Username is required",
      "firstName": "First name is required",
      "lastName": "Last name is required"
    }
  }
  ```
### View Products (Explore Page)
#### The user is able to view all products displayed on the "Explore" page.
- Require Authentication: False
- Request:
  - Method: `GET`
  - URL: /explore/products
  - Headers:
    - Content-Type: application/json
  - Body: None

- Successful Response: All products.
  -  Status Code: `200`
  -  Headers:
    - Content-Type: application/json
  - Body:
  ```
  {
    Products: {
      id: 1,
      brand_name: "CeraVe",
      product_name: "Eye Repair Cream",
      product_type: "Eye Cream",
      description: "CeraVe Eye Repair Cream is ophthalmologist-tested and features a non-greasy, fast-absorbing, fragrance-free formula that works to minimize the appearance of dark circles and eye puffiness.",
      key_ingredients: "Ceramides, Hyaluronic Acid, Niacinamide",
      skin_concern: "Dryness, Aging",
      product_link: "https://www.cerave.com/skincare/moisturizers/eye-repair-cream",
      notes: "Not too sure if I would buy this again, but i'm liking it so far!"
      user_id: 2
    }
  }







### View Product Details
### Add A Product
### Update A Product
### Delete A Product
### View Collections
### View Collection Details
### Add A Collection
### Update A Collection
### Delete A Collection
### Create A Favorite
### Remove A Favorite


