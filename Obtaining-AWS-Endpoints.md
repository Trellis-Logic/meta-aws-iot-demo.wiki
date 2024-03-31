# Overview

The Yocto image built by this repo requires definition of endpoints specific to reach your AWS instance.  See the relevant section of the README [here](https://github.com/Trellis-Logic/meta-aws-iot-demo?tab=readme-ov-file#aws-environment-setup).

This page describes the process you can use to find and define these.

## AWSIOT_ENDPOINT

This endpoint definition is used for all AWSIoT actions, including secure tunneling.  You can find this in the AWS IoT Core console under `AWSIoT->Settings`

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/dcf91025-dd71-458f-868c-02b46e11ce14)

### AWS_CREDENTIALS_ENDPOINT

This endpoint definition is used for S3 authentication to the bucket containing update images.  To find this one, go to [Cloudshell](https://aws.amazon.com/cloudshell/) on your AWS instance (or configure the AWS CLI) and enter this command:
```
aws iot describe-endpoint --endpoint-type iot:CredentialProvider
```

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/4b81e60f-dd88-42de-905d-1e15c5aea1e1)

Copy the resulting `endpointAddress` value and use it to set the `AWS_CREDENTIALS_ENDPOINT` variable as described in the README.


