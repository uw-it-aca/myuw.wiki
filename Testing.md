# Testing with node

`docker-compose -f docker-compose.dev.yml run jest`

other things
django-test|eslint-fix|eslint|jest

# Testing with Cypress

Cypress is end to end testing framework that will allow myuw to test the various components with real mock data.

## Headless

Run in **myuw project root** `docker-compose -f docker-compose.dev.yml run cypress`
It will output a video of each test inside `cypress/videos`

You will need to rebuild the `cypress` test container if any of the following files are modified:
1. package.json
2. Docker.cypress

You can do so with `docker-compose -f docker-compose.dev.yml build cypress`

## With GUI (not recommended over SSH)

Run the following inside **myuw project root**:

1. `npm install .`
2. `npx cypress open-ct`

This will open the Cypress GUI and allow you to run the tests and see them running in a browser.

It will output a video of each test suite inside `myuw/cypress/videos`

It will output screenshots of any errors/failing tests it encountered inside `myuw/cypress/screenshots`

