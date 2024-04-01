# Overview

Once you've [Created Update Job Data and Templates](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Create-Update-Job-Content-and-Templates) you are now ready to reference your template in the update job you deploy to target.

## Steps

1. Go to AWSIoT->Manage->Remote Actions->Jobs.
2. Click "Create job"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/03e78703-5110-4a03-a662-b88ce872d9a9)

3. Click "Create Custom Job"
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/a92b051c-3094-4673-aea6-b019c71fe28a)

4. In Job properties, provide a unique job name.  You could use something like `update-device-XYZ-to-release-Z`

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/09c0f222-7424-44e1-8535-9b21dd16f933)

5. In the "Job targets" section on the next page, select your thing on the "Things to run this job" drop-down

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/ef81cfb8-7413-4838-a34f-a1895ae2d422)

6. In the Job document section, select "From template" and "Custom templates".  Then select the template you created previously when [Creating Update Job Content and Templates](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Create-Update-Job-Content-and-Templates)

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/1b3b6be7-a123-4598-ac59-e1ec9f520f0f)

7.  On the next page, select "Snapshot" job type and click "Submit"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/f5eb965d-1ffc-43e9-a82e-26f009511546)


# On Device Verification

1. On the device, you can verify the update job status using `journalctl --follow -u aws-iot-device-client`.  You should see content like this indicating the job has started.

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/b6ff13e1-eee9-4a72-b15c-a166b680cd0c)

2. You can query the current update slot using `rauc status`.

3. One minute after completion, the device should reboot.

4. You should now see that the device is booted to the alternate slot using `rauc status`.

# AWS Cloud Verification

1. At AWSIoT->Manage->Remote actions->Jobs->your job name, select the "Job executions" tab.
2. Scroll down to the "Job executions" section and select the thing name.
3. The status should show the job status.  The stderr and stdout should show output from the update script

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/559290c3-b4c6-45de-8f6a-d3f6559c8a84)

 

