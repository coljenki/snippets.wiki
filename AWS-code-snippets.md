# Amazon Web Services code snippets.

The first snippet here is the code required to set create a public bucket policy on an s3 bucket configured as a static web site, [here](https://github.com/coljenki/snippets/blob/master/__aws/__s3/bucket-policy-web-public-access.md). Configuring a bucket as a static web site does not automatically mean that all objects in the bucket are visible, which can cause issues if you forget to change the properties of a file you upload.
 