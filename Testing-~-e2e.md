# e2e process

## Under docker

### Automatically run

```
cd gnss-site-manager
docker-compose up e2e-tests [-d]
```
The `-d` is optional.  If not present you can see the steps that are performed.  `-d` means to put into background.

### Manually run

This allows you to be able to run the commands to see what is going on.

```
cd gnss-site-manager
docker-compose run e2e-tests
npm run webdriver-start &
npm run serve.e2e
npm run e2e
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
