### Unit tests

- Mocha: test framework
- Chai: assertion library
- Karma: test runner
- **Server**: Mocha + Chai
- **Client**: Mocha + Chai + Karma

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

#### Using Protractor with Travis: work in progress

- http://dev.topheman.com/setup-travis-ci-saucelabs-for-protractor/

### Test Coverage

[Istanbul](https://github.com/gotwarlost/istanbul)

- Transparent coverage of Node unit tests.


