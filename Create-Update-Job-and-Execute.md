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






