## API Test
To validate the functionality and performance of the Thai Movie Information API, ensuring that it accurately fetches and displays movie details, lists of movies by various filters, and platform availability as specified in the requirements.

## Scope
1. Testing will cover all endpoints exposed by the API.
2. Functional testing will be performed on each endpoint to verify the correct responses are returned for a variety of input values.

## Tool
1. Unittest for automate testing.
2. Postman for manual testing.
3. JMeter for performance testing.

## Test Environment
1. MacBook Air M2 2023, 15 inch - macOS Ventura 13.5.1 - Safari - Wifi
2. MacBook Air M2 2022, 13 inch - macOS Sonoma 14.3.1 - Chrome - Wifi

## Test Scenario
### 1. Retrieve All Movies
To verify that the API can return a list of all available movies.

* #### Test Case 1.1 Verify request all movies
  * Test Steps - Send a GET request to `/TH-Movie/movies`.
  * Expected Result - List of all movies.

### 2. Retrieve Specific Movie
To verify that the API can return the specific movie with information and handles errors gracefully.

* #### Test Case 2.1 - Verify request valid movie
  * Test Steps - Send a GET request to `/TH-Movie/movies/{movie_id}` with a valid movie ID.
  * Expected Result - List of movies with the specified movie ID.

* #### Test Case 2.2 - Verify request invalid movie
  * Test Steps - Send a GET request to `/TH-Movie/movies/{movie_id}` with a invalid movie ID.
  * Expected Result - The API returns a 404 Not Found

### 3. Retrieve List Movie By Filter 
To verify that the API can return the list of movie filtered by various criteria.

* #### Test Case 3.1 - Verify request movie filter by actor
  * Test Steps - Send a GET request to `/TH-Movie/movies/actor/{actor_id}` with a known actor ID.
  * Expected Result - List of movies with the specified actor.
 
* #### Test Case 3.2 - Verify request movie filter by release year
  * Test Steps - Send a GET request to `/TH-Movie/movies/year/{year}` with a known release year.
  * Expected Result - List of movies with the specified release year.

* #### Test Case 3.3 - Verify request movie filter by gender
  * Test Steps - Send a GET request to `/TH-Movie/movies/gender/{gender}` with a known gender.
  * Expected Result - List of movies with the specified gender.

* #### Test Case 3.4 - Verify request movie filter by age
  * Test Steps - Send a GET request to `/TH-Movie/movies/age/{age}` with a known age.
  * Expected Result - List of movies with the specified age.

* #### Test Case 3.5 - Verify request movie filter by age and gender
  * Test Steps - Send a GET request to `/TH-Movie/movies/gender/{gender}/age/{age}` with a known age and gender.
  * Expected Result - List of movies with the specified age and gender.

* #### Test Case 3.6 - Verify request movie filter by platform
  * Test Steps - Send a GET request to `/TH-Movie/movies/platform/{platform_id}` with a known platform ID.
  * Expected Result - List of movies with the specified age.

### 4. Retrieve Platform Availability
To verify the API return lists of platform where movies are available.

* #### Test Case 4.1 - Verify request platform where available
  * Test Steps - Send a GET request to `/TH-Movie/movies/{movie_id}/platform` with a valid movie ID.
  * Expected Result - List of platforms where the movie is available.

## Test Execution
1. Automated tests will be written and executed for each endpoint using the specified test cases.
2. Manual testing will also be conducted particularly for scenarios that might involve complex user interactions.
3. Performance tests will be conducted after functional tests confirm the correctness of the API responses.