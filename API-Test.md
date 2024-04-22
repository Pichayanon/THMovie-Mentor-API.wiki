## API Test
To validate the functionality and performance of the Thai Movie Information API, ensuring that it accurately fetches and displays movie details, lists of movies by various filters, and platform availability as specified in the requirements.

## Scopes
1. Testing will cover all endpoints exposed by the API.
2. Functional testing will be performed on each endpoint to verify the correct responses are returned for a variety of input values.

## Tools
1. Unittest for automate testing.
2. Postman for manual testing.
3. JMeter for performance testing.

## Test Scenarios
### 1. Retrieve All Movies
To verify that the API can return a list of all available movies without any filters or parameters.

* #### Test Case 1.1 Request All Movies
  * Step: Send a GET request to `/TH-Movie/movies`.
  * Expected Result: List of all movies.

### 2. Retrieve Specific Movie
To verify that the API can return the movie accurate information and handles errors gracefully.

* #### Test Case 2.1 - Valid Movie Request
  * Description: Retrieve information for a valid movie ID.
  * Steps: Send a GET request to `/TH-Movie/movies/{movie_id}` with a valid movie ID.
  * Expected Result: List of movies with the specified movie ID.

* #### Test Case 2.2 - Invalid Movie Request
  * Description: Retrieve information for an invalid movie ID.
  * Step: Send a GET request to `/TH-Movie/movies/{movie_id}` with a invalid movie ID.
  * Expected Result: The API returns a 404 Not Found

### 3. Retrieve List Movie By Filter 
To verify the API correctly filters movies by various criteria.

* #### Test Case 3.1 - Filter by Actor
  * Description: Get movies featuring a specific actor.
  * Step: Send a GET request to `/TH-Movie/movies/actor/{actor_id}` with a known actor ID.
  * Expected Result: List of movies with the specified actor.
 
* #### Test Case 3.2 - Filter by Release Year
  * Description: Get movies featuring a specific release year.
  * Step: Send a GET request to `/TH-Movie/movies/year/{year}` with a known release year.
  * Expected Result: List of movies with the specified release year.

* #### Test Case 3.3 - Filter by Gender
  * Description: Get movies featuring a specific gender.
  * Step: Send a GET request to `/TH-Movie/movies/gender/{gender}` with a known gender.
  * Expected Result: List of movies with the specified gender.

* #### Test Case 3.4 - Filter by Age
  * Description: Get movies featuring a specific age.
  * Step: Send a GET request to `/TH-Movie/movies/age/{age}` with a known age.
  * Expected Result: List of movies with the specified age.

* #### Test Case 3.5 - Filter by Platform
  * Description: Get movies featuring a specific platform.
  * Step: Send a GET request to `/TH-Movie/movies/platform/{platform_id}` with a known platform ID.
  * Expected Result: List of movies with the specified age.

### 4. Retrieve Platform Availability
To verify the API correctly lists of platform where movies are available.

* #### Test Case 4.1 - Retrieve Platform Availability
  * Steps: Send a GET request to `/TH-Movie/movies/{movie_id}/platform` with a valid movie ID.
  * Expected Result: List of platforms where the movie is available.