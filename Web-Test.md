## Web Test
To verify the functionality, usability, and responsiveness of the web application designed to display movie cards on the home page, enable movie search by name, provide detailed movie information upon clicking a movie card, and allow filtering by genre, gender, age, platform, and release year.

## Scope
1. Testing will cover the entire web interface, focusing on user interactions and data correctness.
2. Functional testing will validate the search, filter, and navigation functionalities across different browsers and devices.

## Tool
1. Selenium for automated browser testing.
2. Postman for API testing to ensure the backend correctly supports the frontend functionalities.
3. JMeter for performance testing.

## Test Environment
1. MacBook Air M2 2023, 15 inch - macOS Ventura 13.5.1 - Safari - WiFi
2. MacBook Air M2 2022, 13 inch - macOS Sonoma 14.3.1 - Chrome - WiFi

## Test Scenario
### 1. View All Movies on Home Page
To verify that the home page correctly displays all movie cards upon initial load.

* #### Test Case 1.1 Verify that all movies are displayed properly on the home page upon accessing the website.
  * Test Steps
     1. Open the web application in a browser.
     2. Observe the home page for the display of movie cards.
  * Expected Result - All movie cards should be visible and displayed in an organized manner as soon as the home page loads. 

### 2. Search Functionality
To verify that the search functionality is effective and responsive.

* #### Test Case 2.1 Verify the functionality of the search bar when entering a complete movie name.
  * Test Steps
     1. Enter a complete name of a movie into the search bar.
     2. Observe the responsiveness and accuracy of the search results.
  * Expected Result - The page should display movie cards that match the search query, showing only those relevant to the entered movie name.

* #### Test Case 2.2 Verify the functionality of the search bar when entering a partial movie name.
  * Test Steps
     1. Enter a partial name of a movie into the search bar.
     2. Observe the responsiveness and accuracy of the search results.
  * Expected Result - The page should display movie cards that match the search query, showing only those relevant to the entered movie name.

### 3. View Movie Detail
To verify that clicking on a movie card opens a detailed view of the movie.

* #### Test Case 3.1 Verify that clicking on any movie card redirects to a page displaying comprehensive movie information.
  * Test Steps
     1. Click on any movie card on the home page.
     2. Observe the responsiveness and accuracy of movie details.
  * Expected Result - The movie card should display the information about the movie.

### 4. Filter the Movies
To verify that functionality of the filter page can filter movies based on specified criteria.

* #### Test Case 4.1  Verify that applying various filters like genre, gender, age, platform, and release year correctly affects the movie list displayed.
  * Test Steps
     1. Navigate to the filter page.
     3. Select and apply various filters.
     2. Observe the responsiveness and accuracy of list movies.
  * Expected Result - The movies displayed after applying filters should align strictly with the selected criteria.

## Test Execution
1. Automated tests will be written and executed for each endpoint using the specified test cases.
2. Manual testing will also be conducted particularly for scenarios that might involve complex user interactions.
3. Performance tests will be conducted after functional tests.