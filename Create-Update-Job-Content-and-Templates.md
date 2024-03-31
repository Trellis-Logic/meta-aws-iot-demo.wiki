# Overview

This page describes how to create an AWS IoT Job for firmware update.

## Prerequisites

You will first need to follow the sequence [here](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki) to create things, IoT and IAM policies, and complete a build of the image.

## Uploading Image File(s)

Using the AWS S3 console, upload the update file from your `build/output/tmp/deploy/images/${MACHINE}` subdirectory after your build completes.  When using rauc, the name will be something like `update-bundle-${MACHINE}.raucb`.

Upload this to the `update-images` bucket you created with the instructions [here](https://github.com/Trellis-Logic/meta-aws-iot-demo/wiki/Creating-IAM-Policies-for-S3-bucket-access#create-s3-buckets).

## Create and Upload Job File(s)

1. Create a local json file with this content, replacing `${your-project-or-company}-update-images` with the S3 image and `${your-update-file}` with the name of the file you uploaded in the previous step.

The command reference below refers to the [update-image.py](https://github.com/Trellis-Logic/meta-aws-iot-demo/blob/main/recipes-demo/aws-jobs/files/update-image.py) file installed in your built image.
```
{
    "_comment": "This sample JSON file can be used for performing an image update on a device.",
    "version": "1.0",
    "steps": [
        {
            "action": {
                "name": "Update-Image",
                "type": "runCommand",
                "input": {
                    "command": "/sbin/aws-iot-device-client-handlers/update-image.py,s3://${your-project-or-company}-update-images/${your-update-file}"
                },
                "runAsUser": "root"
            }
        }
    ]
}
```
Name the file `update-image-${your-update-file}.json`.

2. Upload the file to your S3 jobs bucket at `${your-project-or-company}-update-jobs`.  The json file should look something like this.

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/848e996e-e559-443e-8a8c-c5fb2900d34c)

3. Repeat for any update bucket files.

## Create Job Templates

Now that we have job definitions, we can reference them to create and run jobs through AWSIoT through job templates.

1. Go to AWSIoT->Remote Actions->Job Templates

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/63ea9dd8-fe31-4380-abcf-165129045c1e)

2. Click "Create job template"

![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/dfb81a78-a4de-45ef-ab19-d3d0224c9425)

3. Name the job template `update-image-${your-update-file}`

4. In the job description reference something about the image.

5. In the "S3 URL", select the S3 bucket location where you uploaded the image json file, `${your-project-or-company}-update-jobs/update-image-${your-update-file}.json`
![image](https://github.com/Trellis-Logic/meta-aws-iot-demo/assets/227565/f66bf886-922d-4955-a392-6dd12c90c6f6)

6. Click "Create Job Template" at the bottom.

7. Repeat for any additional images.
