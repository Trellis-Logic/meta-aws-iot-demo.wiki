# Overview

You need to create policies which allow your device certificate (and by extension, the thing associated with it) to perform actions on your AWS account.  This page describes the steps necessary to support the functionality in this demo repository.

## Customizing Templates

In the templates below, you need to replace `${your-region}` and `${your-account-id}` below where
* `${your-region}` indicates the region used for your AWS Account/billing, for instance `us-west-2`.  You can find this in the drop-down menu at the top right of your AWS Web Console login 
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/3676ec83-ebd7-4b9d-8702-59838c863355)
* `${your-account-id}` is the account ID listed under your username in the drop down menu at the top right of your AWS Web Console login.  Its shown there as a series of 4 digit numbers specified by `-`, for instance `1234-5678-9012`, however you'll enter below without the `-` values

## SSH Secure Tunneling
### Tunnel topic access (iot-ssh-tunnel)

For SSH Secure Tunneling, you need only one policy.  Replace the variables in the templates for region and account ID as discussed above.
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:${your-region}:${your-account-id}:client/${iot:Connection.Thing.ThingName}"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Publish",
        "iot:Receive"
      ],
      "Resource": "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/*"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": "arn:aws:iot:${your-region}:${your-account-id}:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/*"
    }
  ]
}
```
1. After substituting as described above, go to AWSIot->Security->Policies in the AWS Web Console and click "Create Policy"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/e5c21036-60d8-4626-a699-7d98b93b1860)

2. Enter a policy name.  For this example we will use `iot-ssh-tunnel`

3. Click the "JSON" button on the right side of the policy builder and copy the text above, substituted with your region and account id

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/9328c3e9-6c85-4573-91bc-01c34b8f8824)

4. Click "Create" to create the policy

## Jobs

To support AWS Jobs for Device Update, two policies are required.

### IoT Jobs Policy (iot-aws-jobs)

This policy supports the communication between AWS IoT Core and the jobs endpoints used by aws-iot-device-client.  Replace the variables in the templates for region and account ID as discussed above.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:${your-region}:${your-account-id}:client/${iot:Connection.Thing.ThingName}"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Publish",
      "Resource": [
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/start-next",
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/*/update"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": [
        "arn:aws:iot:${your-region}:${your-account-id}:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/jobs/start-next/accepted",
        "arn:aws:iot:${your-region}:${your-account-id}:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/jobs/start-next/rejected",
        "arn:aws:iot:${your-region}:${your-account-id}:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/jobs/*/update/accepted",
        "arn:aws:iot:${your-region}:${your-account-id}:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/jobs/*/update/rejected",
        "arn:aws:iot:${your-region}:${your-account-id}:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/jobs/notify-next"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "iot:Receive",
      "Resource": [
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/start-next/accepted",
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/start-next/rejected",
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/*/update/accepted",
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/*/update/rejected",
        "arn:aws:iot:${your-region}:${your-account-id}:topic/$aws/things/${iot:Connection.Thing.ThingName}/jobs/notify-next"
      ]
    }
  ]
}
```
1. After substituting values in the template as described above, go to AWSIot->Security->Policies in the AWS Web Console and click "Create Policy"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/e5c21036-60d8-4626-a699-7d98b93b1860)

2. Enter a policy name.  For this example we will use `iot-aws-jobs`

3. Click the "JSON" button on the right side of the policy builder and copy the text above, substituted with your region and account id

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/9328c3e9-6c85-4573-91bc-01c34b8f8824)

4. Click "Create" to create the policy

### IoT S3 Bucket Access (iot-s3-access-role-alias-policy)

This policy provides read access to the S3 bucket used to deliver update files to your device.  It won't be useful until you complete the steps to [Create Policies for S3 access](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Creating-IAM-Policies-for-S3-bucket-access), however you can create the policy before you finish these steps.

```
{
  "Version": "2012-10-17",
  "Statement": {
    "Effect": "Allow",
    "Action": "iot:AssumeRoleWithCertificate",
    "Resource": "arn:aws:iot:${your-region}:${your-account-id}:rolealias/iot-s3-access-role-alias"
  }
}
```
1. After substituting values in the template as described above, go to AWSIot->Security->Policies in the AWS Web Console and click "Create Policy"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/e5c21036-60d8-4626-a699-7d98b93b1860)

2. Enter a policy name.  For this example we will use `iot-s3-access-role-alias`

3. Click the "JSON" button on the right side of the policy builder and copy the text above, substituted with your region and account id

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/9328c3e9-6c85-4573-91bc-01c34b8f8824)

4. Click "Create" to create the policy