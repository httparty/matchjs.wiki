### Unit tests

[Jasmine](http://jasmine.github.io/)

- Unit tests on the client/server
- Batteries included testing framework

[Karma](https://karma-runner.github.io/0.13/index.html)

- Use Case: unit tests for the logic of your Angular controllers, directives, and services should be run using Karma. 
- Test Runner that runs your unit tests in the browser
- Recommended by the Angular team

### Integration Testing

[Frisby.js](http://frisbyjs.com/)
- Use case: testing REST APIs exposed with Express.
- API testing framework based on Jasmine.

###End to End Testing

[Protractor](https://angular.github.io/protractor/#/)

- Use Case: big tests in which you have a running instance of your entire application should be run using Protractor. Protractor is intended to run tests from a user's point of view.
- Simulates user interactions
- Angular focused testing framework
- Recommended by Angular team

#### Prerequisites to getting Protractor to work locally:

Protractor provides a wrapper around WebDriverJS, the JavaScript bindings for Selenium Webdriver, to run end to end tests against an AngularJS application running live in a browser.

You will need Chrome and [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed.

- `npm install -g protractor`
- `webdriver-manager update`
- `webdriver-manager start`
- Leave the webdriver server running. Open another tab and run `gulp e2e`

### Test Coverage

[Istanbul](https://github.com/gotwarlost/istanbul)

- Transparent coverage of Node unit tests.


