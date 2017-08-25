The following instruction was adapted from Amazon's official instruction on how to launch an AWS marketplace instance.  Click [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/launch-marketplace-console.html) to view the original instruction

**To launch an instance from the AWS Marketplace using the launch wizard**

1. Open the Amazon EC2 console at [https://console.aws.amazon.com/ec2](https://console.aws.amazon.com/ec2).

2. From the Amazon EC2 dashboard, choose Launch Instance.

3. On the Choose an Amazon Machine Image (AMI) page, search XXX, then choose.

4. A dialog displays an overview of the product you've selected. You can view the pricing information, as well as any other information that the vendor has provided. When you're ready, choose Continue.

5. On the next pages of the wizard, you can configure your instance, add storage, and add tags. Choose Next until you reach the Configure Security Group page.

6. The wizard creates a new security group according to the vendor's specifications for the product. The security group may include rules that allow all IPv4 addresses (0.0.0.0/0) access on SSH (port 22) on Linux or RDP (port 3389) on Windows. We recommend that you adjust these rules to allow only a specific address or range of addresses to access your instance over those ports.

7. When you are ready, choose Review and Launch.

8. On the Review Instance Launch page, check the details of the AMI from which you're about to launch the instance, as well as the other configuration details you set up in the wizard. When you're ready, choose Launch to select or create a key pair, and launch your instance.

9. Depending on the product you've subscribed to, the instance may take a few minutes or more to launch. You are first subscribed to the product before your instance can launch. If there are any problems with your credit card details, you will be asked to update your account details. When the launch confirmation page displays, choose View Instances to go to the Instances page.
