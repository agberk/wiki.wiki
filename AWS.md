# Amazon Web Services (AWS)

## Permissions
It seems to be very difficult to grant a very granular set of permissions in AWS; this would be useful for giving a 3rd party access to your account to do work for example. Only some actions in AWS can be restricted to particular resources - others can only be restricted for all resources.

* Granting IAM Users Required Permissions for Amazon EC2 Resources - reference for supported and unsupported resource-level actions - http://docs.aws.amazon.com/AWSEC2/latest/APIReference/ec2-api-permissions.html#nacl
* Supported Resource-Level Permissions for Amazon EC2 API Actions - reference for supported resource-level actions http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-supported-iam-actions-resources.html
* Amazon Resource Names (ARNs) and AWS Service Namespaces - used to specify resources in policies http://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html#arn-syntax-ec2
* Demystifying EC2 Resource-Level Permissions - contains some useful examples - https://blogs.aws.amazon.com/security/post/Tx2KPWZJJ4S26H6/Demystifying-EC2-Resource-Level-Permissions
