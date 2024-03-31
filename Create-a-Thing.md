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

4. Enter the thing name and click Next.  For this demo we will use `rpi-cu-demo`

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/236a1db5-94ca-4b2a-8a75-42fa99353954)

5. Select "Auto Generate Certificate"
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/96966f83-c130-423c-bca3-97f344874b0c)

6. If Creating your first "Thing" in this AWS Account you'll need to start by [Creating Policies for associated services](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Creating-AWS-IoT-Policies).  Otherwise you can select the policies already created in those steps.  You can also attach these policies later after creating your "Thing"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/b3f27126-bf79-4c6b-8411-a8ec47b03019)

Click "Create Thing" to create the thing.

7. In the following window, download the Device certificate, public key file, private key file, and Root CA 1 file.  Note that your browser may reject the download of the device certificate without additional steps.  Check your download status window in your browser if you don't see this file in your Downloads directory.

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/e2c2b583-5a73-4142-bf4e-3717a0064f05)

8. Make a directory in your downloads folder with your thing name, in this case `rpi-cu-demo` and place the downloaded files inside.
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/caf598a8-7071-4a41-8202-4ff99c40fc33)

9. Zip the directory to a zip file based on your thing name, in this case `rpi-cu-demo.zip`.  We'll use this with the [setup-device-certs.sh](https://github.com/Trellis-Logic/meta-aws-iot-demo/blob/main/scripts/setup-device-certs.sh) script in a later step after the initial boot of the device.

