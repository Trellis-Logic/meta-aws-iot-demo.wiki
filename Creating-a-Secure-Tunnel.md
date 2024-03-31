# Overview

This page explains the steps to create a secure tunnel, after following setup steps to build and deploy your image.

# Prerequisites

1. Configure AWSIoT
2. Add a thing to AWS Iot
3. Configure and build your image.
4. Deploy your image to the device.
5. Setup device certs.

# Steps

1. Open your AWS Console and go to the IoT console
2. Select "Secure Tunnels" under Manage->Remote actions.

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/cb336eb6-e52d-46c6-afb7-4a1cb11ede7c)

3. Click the "Create Tunnel" button on the right side of the screen.

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/92880902-7022-4359-a21b-549fd0bca7c9)

4. Select "Quick setup (SSH)"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/04a9579f-60b2-4d36-86f3-c22c59dc468d)

5. Click "Edit" to configure the tunnel

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/3618eaff-97fd-46e8-af6a-4a8ca05f05bf)

6. Choose the thing to connect to in the "Destination Configuration" section
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/87243964-78f7-477d-ac61-d2e924fb0da0)

7. Click "Confirm and create"
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/8801bc5a-c438-4764-9d04-34b1b08f3b2f)

8. You may ignore the access tokens for source and destination for this example, as we will use the SSH console built in to the AWS Website.  Click "Done" here.
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/b55746fd-89f6-4dd3-b446-ba9afed90d09)

9. Click "Connect" on the Secure Shell SSH section of the page

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/25d00ed1-1046-4b2d-b2bc-f3e896ddef66)

10. In the "Connect" dialog, select "Password" and specify the username and password (default is `root` and `root` for the demo image)
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/3256b395-a9da-4fcb-8861-c07cb722d5a2)

11. You should now see an interactive terminal like this:
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/3c2f00dd-29b5-4690-b317-588d508b02af)

# Reconnecting to an existing tunnel

The tunnel costs $1.00 to open.  It will remain open for 12 hours by default.  If you disconnect from the device or web console, use the "Generate new access tokens" button to restart a session

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/de1dc251-151e-416f-b526-c2fddf9032be)



