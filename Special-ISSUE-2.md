# Special ISSUE 2: what happens when you reboot an instance and what can you do?

Everytime when an instance is restarted or rebooted in AWS, it's public IPV4 address changes. And the public IPV4 address URL which we used to accesss before, no longer works. Thus, we can use Elastic IP offered by AWS. We can create an elastic IP for any instance and it helps us from this problem.

Below are the screenshots for creating elastic Ip.

### what are the fees incurred?
There is no fee incuured as Elastic IPs are totally free, as long as they are being used by an instance. 

An Elastic IP address doesn’t incur charges as long as all the following conditions are true:

- The Elastic IP address is associated with an EC2 instance.
- The instance associated with the Elastic IP address is running.
- The instance has only one Elastic IP address attached to it.
- The Elastic IP address is associated with an attached network interface, such as a Network Load Balancer or NAT gateway.

### Step1: Go to the Elastic Ip and click on "Associate Elastic IP address" button

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue2Images/ElasticIp1.png)

### Step2: The below page opens up . Here select the instance which you want to associate with and click on the "Associate" button.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue2Images/ElasticIp2.png)

### Step3: Now the Elastic IP is associated successfully and below is the Summary page where we can see the Associated Instance and other details.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue2Images/ElasticIp3.png)