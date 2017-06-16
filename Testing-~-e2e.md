h1. e2e process
```
cd gnss-site-manager
npm run webdriver-start &
npm run serve.e2e
npm run e2e
```

The last two steps may be achieved with `npm run e2e.ci` (but we are still testing).

h1. Problems starting tests on dev machines

We found we had to perform these steps to be able to run e2e on our dev boxes:
* edit `gnss-site-manager/tools/config/seed.config.ts` and add `browser: 'chromium-browser'` under `port: this.PORT` in the `defaults` block.
* Make sure the `gnss-site-manager/protractor.conf.js` specifies the `chrome` browser
