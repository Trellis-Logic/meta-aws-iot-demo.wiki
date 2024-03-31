# Overview
AWS IoT Jobs support store your update file in any location accessible to your end device.  For the purpose of this demo, we will use an [Amazon S3](https://aws.amazon.com/pm/serv-s3) bucket.

The credential scheme used for S3 bucket access is different than the credential scheme used for AWS IoT communication.  Your device certificate and private key must be exchanged for short term session credentials which can provide access to the S3 bucket containing the update file.  This page discusses the steps required to accomplish this.

If you are the root account on your AWS Account you should have permissions to add these policies yourself.  If not, you may need an IT admin for your organization to add them for you.

The instructions on this page are based on the post at [this link](https://fanchenbao.medium.com/access-aws-s3-bucket-from-aws-iot-thing-in-python3-1ca828456e55) and the page referenced from this one.

# Create S3 Buckets

Create two S3 buckets using the Amazon Web Console.  These can be named anything but one suggestion is something like `<your-project-or-company>-update-images` and `<your-project-or-company>-update-jobs`.  One of these buckets will hold the images we will stream into the device.  The second bucket will hold json files used to define the jobs we'll create for the device.

Here are the buckets I'll use for these instructions: `cu-demo-update-images` and `cu-demo-update-jobs`

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/0e9cbeb9-03fe-4b31-ae0d-f8163b04fb39)

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/d6fd4d1a-725d-412f-9bcd-7a8ec88bb13d)

# Setup S3 Bucket Access for Things

Following instructions in [this page](https://fanchenbao.medium.com/access-aws-s3-bucket-from-aws-iot-thing-in-python3-1ca828456e55) - set up the ability to exchange the device certificate from AWSIoT for a credential which allows S3 bucket access (for software download/retrieval).


## Create S3 bucket access policy

Under IAM->Access management->Policies click Create Policy

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/01137283-6e2d-478c-9f64-81b66cce5f51)

Switch to JSON view and add this content, replacing `${your-project-or-company}-update-images` with the S3 update-images bucket you created above.
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::${your-project-or-company}-update-images"
        },
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::${your-project-or-company}-update-images/*"
        }
    ]
}
```
Your policy should look something like this, substituting your correct S3 bucket name
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/111a54c3-0384-40a1-a99c-445577e6311d)

2. Click "Next"
3. Enter policy name "iot-S3-update-images-access" and click "Create Policy"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/fb35aa4d-fec4-4a53-9fea-335bf4e7a95a)

## Create Assume Role Trust Policy

Next we need to create the ability to assume a role through the AWS credentials service which can give us access to the policy we created.

1. Under IAM->Roles select "Create Role"
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/4a72bfb8-de2b-4774-bfd2-646059e1d09e)

2. Select "Custom Trust Policy"

3. Fill with this content:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "credentials.iot.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```
4. At the "Add permissions" step, attach the policy you created in the previous step, `iot-S3-update-images-access` and click next

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/e74c5b9c-197b-4fc9-8358-a1b8371ab048)

5. For role name, use `iot-S3-update-images-access-role` and for description use `A role for accessing update images as an IoT Thing`

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/0a6cc483-21e0-438f-8528-77922156a545)

6. Click "Create Role"

## Create Role Alias Policy

Next we will create a role alias, which we can reference from the AWSIoT policy we define [here](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Creating-AWS-IoT-Policies#iot-s3-bucket-access-iot-s3-access-role-alias-policy).

1. Go to AWSIoT (IoT Core)->Security->Role Aliases.
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/d2dd9b71-bf15-4d46-8254-a060e11e164c)

2. Click the "Create role alias" button.
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/be4adc9b-2f9a-46a5-872e-dd8fa3c64208)

3. Enter name `iot-s3-access-role-alias`.  Note that this name is expected to match the definition of `AWS_S3_ACCESS_ROLE_ALIAS` at [this location](https://github.com/Trellis-Logic/meta-aws-iot-demo/blob/main/recipes-iot/aws-iot-device-client/files/aws-environment.env#L1).  If using a different name, you must also change the reference to `AWS_S3_ACCESS_ROLE_ALIAS` in your image.

4. Under the "Role" option select, `iot-S3-update-images-access-role` we created above.
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/bc654426-e329-451c-9673-b9983a3eb96f)

5. Click "Create"
