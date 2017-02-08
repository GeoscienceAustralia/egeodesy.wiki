# How to deploy OpenAM to AWS

1. cd geodesy-web-services-aws
2. Start nix-shell
3. install python3 and pip if lacking
4. `./deploy-infra_openam.sh create adev`
5. cd ..
6. `./codedeploy-OpenAM/deploy.sh adev`

The last step uses the configurations in `s3://geodesy-openam/exports/adevgeodesy-openam.geodesy.ga.gov.au/`

# AmAdmin password

From your terminal run this AWS command:

```
credstash -r ap-southeast-2 get AdevGeodesyOpenAmAdminPassword
```

The key was found in `geodesy-web-services-aws/deploy-infra_openam.sh`.

# Normal geodesy

1. cd geodesy-web-services-aws
2. Start nix-shell
3. ./deploy-infra.sh create dev
4. Change health test in AWS ????
5. ./codedeploy-WebServices/depoly.sh
6. ./codedeploy-GeoServer/depoly.sh
7. Change back health test in AWS ????