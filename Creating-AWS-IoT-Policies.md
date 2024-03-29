# Overview

You need to create policies which allow your device certificate (and by extension, the thing associated with it) to perform actions on your AWS account.  This page describes the steps necessary to support the functionality in this demo repository.

## SSH Secure Tunneling

For SSH Secure Tunneling, you need only one policy.  Replace `${your-region}` and `${your-account-id}` below where
* `${your-region}` indicates the region used for your AWS Account/billing, for instance `us-west-2`.  You can find this in the drop-down menu at the top right of your AWS Web Console login 
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/3676ec83-ebd7-4b9d-8702-59838c863355)
* `${your-account-id}` is the account ID listed under your username in the drop down menu at the top right of your AWS Web Console login.  Its shown there as a series of 4 digit numbers specified by `-`, for instance `1234-5678-9012`, however you'll enter below without the `-` values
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

3. Click the "JSON" button on the right side of the policy builder and copy the text above, substituted with your region and acccount id

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/9328c3e9-6c85-4573-91bc-01c34b8f8824)

4. Click "Create" to create the policy
