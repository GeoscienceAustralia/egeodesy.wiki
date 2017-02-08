# Preparation

1. `cd geodesy-web-services-aws`
2. `nix-shell`
3. install python3 and pip if lacking - `python` and nix will tell you if needed.  Then `pip` if so.

# Deploy Geodesy && Geoserver to AWS

1. `./deploy-infra.sh create dev`
2. Wait for it to complete - see AWS CloudFormation - https://ap-southeast-2.console.aws.amazon.com/cloudformation/home?region=ap-southeast-2#/stacks?filter=active
2. Change health test - Required because the ELB Health Check will fail until the `codedeploy` has been run, but the 
  1. Go to AWS Auto Scaling Groups - https://ap-southeast-2.console.aws.amazon.com/ec2/autoscaling/home?region=ap-southeast-2#AutoScalingGroups:view=details
  2. Select `DevGeodes-WebServi...`
  3. `Details` tab > `Edit`
  4. Change `Health Check Type` from `ELB` to `EC2`
3. `./codedeploy-WebServices/depoly.sh dev`
4. `./codedeploy-GeoServer/depoly.sh dev`
5. Change back health test 
  1. As above but change `Health Check Type` from `EC2` to `ELB`

# Deploy OpenAM to AWS

4. `./deploy-infra_openam.sh create adev  # NOTE the different stack name`
5. `./codedeploy-OpenAM/deploy.sh adev`

The last step uses the configurations in `s3://geodesy-openam/exports/adevgeodesy-openam.geodesy.ga.gov.au/`

## AmAdmin password

From your terminal run this AWS command:

```
credstash -r ap-southeast-2 get AdevGeodesyOpenAmAdminPassword
```

The key was found in `geodesy-web-services-aws/deploy-infra_openam.sh`.
