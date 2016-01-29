- Getting started: 
  - https://www.airpair.com/angularjs/posts/unit-testing-angularjs-applications
  - https://egghead.io/lessons/angularjs-unit-testing-hello-world

###Testing Pattern:

- Describe the object with type and name.
- Load our object's module.
- Load mock modules as needed.
- Inject dependencies and spy on methods.
- Initialize the object:
  - Services just need to get injected.
  - Controllers are instantiated using the $controller service.
  - We need to $compile directives.
  - Write expectations grouped in describe blocks.