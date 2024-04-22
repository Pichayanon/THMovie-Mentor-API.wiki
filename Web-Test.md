## Web Test
To verify the functionality, usability, and responsiveness of the web application designed to display movie cards on the home page, enable movie search by name, provide detailed movie information upon clicking a movie card, and allow filtering by genre, gender, age, platform, and year.

## Scope
1. Testing will cover the entire web interface, focusing on user interactions and data correctness.
2. Functional testing will validate the search, filter, and navigation functionalities across different browsers and devices.

## Tool
1. Selenium for automated browser testing.
2. Postman for API testing to ensure the backend correctly supports the frontend functionalities.
3. JMeter for performance testing.

## Test Environment
1. MacBook Air M2 2023, 15 inch - macOS Ventura 13.5.1 - Safari - Wifi
2. MacBook Air M2 2022, 13 inch - macOS Sonoma 14.3.1 - Chrome - Wifi

## Test Scenario
### 1. View All Movies on Home Page
To verify that the home page correctly displays all movie cards upon initial load.

* #### Test Case 1.1 Verify that all movies are displayed on the home page when the application is accessed.
  * Test Step
     1. Open the web application in a browser.
     2. Observe the home page for the display of movie cards.
  * Expected Result - All movie cards should be visible and displayed in an organized manner as soon as the home page loads. 

### 2. View All Movies on Home Page
To verify that the search functionality is effective and responsive.

* #### Test Case 2.1 Enter a movie name in the search bar and verify that relevant results appear without error.
  * Test Step
     1. Locate and interact with the search bar at the top of the home page.
     2. Enter the name of a known movie.
     3. Submit the search query.
  * Expected Result - The page should display movie cards that match the search query, showing only those relevant to the entered movie name.

## Test Execution
1. Automated tests will be written and executed for each endpoint using the specified test cases.
2. Manual testing will also be conducted particularly for scenarios that might involve complex user interactions.
3. Performance tests will be conducted after functional tests.