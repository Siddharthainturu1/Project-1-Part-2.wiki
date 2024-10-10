### SPECIAL ISSUE 1: Instance Shutdown and Data Loss

When an Amazon EC2 instance stops running, several things happen:

1. **Data Loss**: If your instance uses instance storage (also known as ephemeral storage), all data stored on that storage will be lost when the instance is stopped or terminated. However, data on EBS (Elastic Block Store) volumes can persist if configured to do so.
   
2. **Freezing an Instance**: To preserve the state of your instance, you can create an Amazon Machine Image (AMI) of your instance before stopping it. This AMI can be stored in Amazon S3 and allows you to recreate or duplicate the instance later.

   - **Steps to Create an AMI**:
     1. Open the EC2 Dashboard.
     2. Select the instance you want to freeze.
     3. Choose **Actions** > **Image** > **Create Image**.
     4. Follow the prompts to name and configure your AMI.
   
   - **Documentation**: More details can be found in the [AWS Documentation on Exporting EC2 Instances](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ExportingEC2Instances.html).

3. **Cost Involved**:
   - **EBS Storage Costs**: You incur charges for the storage used by the EBS volumes and AMIs. Pricing can vary based on the type of EBS volume (e.g., standard, provisioned IOPS).
   - **S3 Storage Costs**: If you export your instance to S3, you'll also incur costs based on the amount of data stored in S3.

---

### SPECIAL ISSUE 2: Instance Reboot and IP Address Changes

1. **Rebooting an Instance**: When you reboot an EC2 instance, the instance retains its data on EBS volumes, and there’s no data loss. However, the public IP address assigned to the instance can change unless you have allocated an Elastic IP.

2. **IP Address Changes**: 
   - **Dynamic Public IP**: EC2 instances launched in a public subnet are assigned a public IP address from a pool of available addresses. When the instance is stopped and restarted, a new public IP address can be assigned.
   - **Elastic IP**: To avoid changing the public IP address, you can allocate an Elastic IP. This is a static IP address that can be associated with your instance. Even if you stop and start the instance, the Elastic IP remains the same.

   - **Documentation**: For more details on addressing and Elastic IPs, refer to the following:
     - [Using Instance Addressing](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html)
     - [Elastic IP Addresses](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

3. **Fees Incurred**:
   - **Elastic IP Costs**: There are no charges for using an Elastic IP address as long as it is associated with a running instance. However, if the Elastic IP is not associated with a running instance, you incur a small hourly charge.
   - **Rebooting Costs**: There are no charges specifically for rebooting an instance. However, you will incur charges for the resources (like EBS volumes) while the instance is running.

4. **Learner Lab Environment**: 
   - **Availability**: The functionality of creating an AMI and using Elastic IP addresses may depend on the specific configurations and restrictions of the learner lab environment. It's essential to check the lab guidelines or restrictions to determine if these features are accessible.

---

These summaries should help you address the special issues for your project. If you need more detailed explanations or specific examples, feel free to ask!