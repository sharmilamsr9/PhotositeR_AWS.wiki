# what happens when an instance stops running?

The data is lost so we need to "freeze" the instance and save it in Amazon S3 as an AMI and then reinstate or duplicate.

### Step1:We will create an image that can be viewed under AMI.Go to -> Actions -> Image and templates -> Create Image.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss1.png)

### Step2: Give the name of the image and click on Create button.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss12.png)

### Step3: You will see a green banner at the top saying Succcessfully created the image.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss13.png)

### Step4: Now restart the stopped instance .So our instance is now in running state.

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss14.png)
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss15.png)

### Step5: Now Go to the AMI and look at the image appearing in the AMI page . Now go to Actions-> Copy AMI

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss16.png)

![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss17.png)
![](https://github.com/sharmilamsr9/PhotositeR_AWS/blob/master/Wiki_Images/Issue1Images/iss18.png)

### Step6: Once these steps are done go to the AWS Command line Interface and do a VM Import/Export.
You can export previously imported EC2 instances using the Amazon EC2 API tools. You simply specify the target instance, virtual machine file format and a destination S3 bucket, and VM Import/Export will automatically export the instance to the S3 bucket.
Thus a copy of server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. Now we  can launch the imported AMI from S3 as an EC2 instance.

OR 

Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. Then Upload the image to the S3 bucket.
Now run the AWS CLI command import-image. Finally the image will be imported as an AMI, then we should launch the instance from an AMI with choosing instance type and configuring it.

## Cost->There is no cost to make an AMI itself, but if you're making it from a running instance you will have to pay the fees for running a micro instance which is about $0.02/hr, depending on availability region . 

