# e2e process

## Under docker

### Automatically run

```
cd gnss-site-manager
docker-compose up e2e-tests [-d]
```
The `-d` is optional.  If not present you can see the steps that are performed.  `-d` means to put into background.

### Manually run

This allows you to be able to run the commands to see what is going on.  *It is also necessary for development to be able to make edits and easily and quickly run tests again*.

```
cd gnss-site-manager
docker-compose build e2e-tests // if something has changed, to rebuild the docker image
docker-compose run e2e-tests bash
cd gnss-site-manager
npm run webdriver-start &    // This starts Selenium to run the tests on the browser
npm run serve.e2e &          // This builds and starts the web app to be tested
npm run e2e                  // This runs the tests that use Selenium to interact with the browser
// OR
```

Another nice piece of functionality is the `element explorer`, which is started with the below and is explained in https://www.youtube.com/watch?v=ZLO6bDaRip4.  *TLDR* - you can interact with ANY page using protractor.  Neat.  Could be used to work out expressions for when writing tests.

```
npm run e2e.live             // To watch for changes and run the tests again
```

The last two steps may be achieved with `npm run e2e.ci` (but we are still testing).

# Building
```
cd gnss-site-manager
docker-compose build e2e-tests
```

# Problems starting tests on dev machines

We found we had to perform these steps to be able to run e2e on our dev boxes:
* edit `gnss-site-manager/tools/config/seed.config.ts` and add `browser: 'chromium-browser'` under `port: this.PORT` in the `defaults` block.
* Make sure the `gnss-site-manager/protractor.conf.js` specifies the `chrome` browser
