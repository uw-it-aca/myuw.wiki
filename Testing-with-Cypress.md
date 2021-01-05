# Warning only available on `vue/cypress` waiting for a [PR](https://github.com/uw-it-aca/myuw/pull/2198).

Cypress is end to end testing framework that will allow myuw to test the various components with real mock data.

# Headless

Run in **myuw project root** `docker-compose -f travis-ci/docker-compose.yml run cypress`

It will output a video of each test suite inside `/tmp/myuw/cypress/videos`

It will output screenshots of any errors/failing tests it encountered inside `/tmp/myuw/cypress/screenshots`

If you want to rebuild the tests run `docker-compose -f travis-ci/docker-compose.yml build .`

### Developing over SSH
1. To view the video over SSH you can use VLC's sftp feature:
   `vlc sftp://<user>@<server>/tmp/cypress/videos/<video name>`

# With GUI (not recommended over SSH)

Run the following inside **myuw project root**:
1. `docker-compose up --build` (run the normal myuw dev container)
2. `cd e2e`
3. `npm install .`
4. `node_modules/.bin/cypress open`

This will open the Cypress GUI and allow you to run the tests and see them running in a browser.

It will output a video of each test suite inside `myuw/cypress/videos`

It will output screenshots of any errors/failing tests it encountered inside `myuw/cypress/screenshots`

