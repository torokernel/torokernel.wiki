# Introduction
This wiki presents how to launch an instance of Toro in Amazon Web Service (AWS). We use as a running example **HelloWorld.pas**. We demonstrate that Toro correctly boots by checking the screen. 

# Requirements
Before going through the steps, you need to install AWS CLI and to have a Bucket named **toroimages**. Then, you have to upload a pre-built image of Toro. For example, you can upload the **HelloWorld** example from [here](https://github.com/torokernel/torokernel/releases/download/master-471/HelloWorld.img).

## Step 1
Create a file named **containers.json** and add the following content:

`  {`
    `"Description": "Hello World in Toro",`
    `"Format": "raw",`
    `"UserBucket": {`
        `"S3Bucket": "toroimages",`
        `"S3Key": "HelloWorld.img"`
    `}`
`}`

and then create a snapshot by doing:

`aws ec2 import-snapshot --disk-container file://containers.json`

You will get something like: 

`import-snap-03e2e560726a41171`

`SNAPSHOTTASKDETAIL	0.0	RAW	3	active	pending`

`USERBUCKET	toroimages	HelloWorld.img`

You have to wait until the importing is **completed**. To check this, execute:

`aws ec2 describe-import-snapshot-tasks --import-task-ids import-snap-03e2e560726a41171`

## Step 2
We are going to create an image from the snapshot. To do this, go first to Snapshot and then tp Actions> Create Image.

[[images/fromaimgetosnap.png]]

## Step 3
We are going to use the created image to create an instance. To do this, go to **Create Instance** and select the corresponding AMI.  

[[images/createinst.png]]

Once running, go to Instance>Actions>Instance Settings>Get Instance screenshot and you will get something like this:

[[images/instancescreen.png]]

# Conclusions
In this wiki, we have shown how to deploy an instance of Toro in the GCE. We have used a simple example that prints something through the serial port. The use of networking remains as future work.  