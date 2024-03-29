# Overview
AWS IoT Jobs will store your update file in an S3 bucket.

The credential scheme used for S3 bucket access is different than the credential scheme used for AWS IoT communication.  Your device certificate and private key must be exchanged for short term session credentials which can provide access to the S3 bucket containing the update file.  This page discusses the steps required to accomplish this.

If you are the root account on your AWS Account you should have permissions to add these policies yourself.  If not, you may need an IT admin for your organization to add them for you.