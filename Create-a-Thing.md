# Requirements

You'll need an AWS Account, or you'll need to [create one](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Creating-your-AWS-Account) if you don't have one yet.

# Overview
In this example we'll create a thing in our AWS instance called `rpi-cu-demo`

1. In your AWS Console, select "AWS IoT->Things->Manage Things"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/c4385d90-2659-40bd-9938-444ebfd8ae33)

2. Click "Create Things" on the right side
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/a021d8f9-5d0c-4d8e-8d29-6e9efafa4546)

3. Select "Next" to Create a single thing
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/3c56e9dd-9e0e-4614-bffe-58d6c25f7a5d)

4. Enter the thing name and click Next

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/236a1db5-94ca-4b2a-8a75-42fa99353954)

5. Select "Auto Generate Certificate"
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/96966f83-c130-423c-bca3-97f344874b0c)

6. If Creating your first "Thing" in this AWS Account you'll need to start by [Creating Policies for associated services](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Creating-AWS-IoT-Policies).  Otherwise you can select the policies already created in those steps.