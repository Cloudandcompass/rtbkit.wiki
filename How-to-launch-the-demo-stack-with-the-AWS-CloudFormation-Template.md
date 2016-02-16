In this document, we will launch an demo RTBkit stack using an Amazon Web Services (AWS) Cloud Formation Template. This template can demonstrate the basic functionality of an RTBkit instance listening to a mock exchange that produces synthetic bid requests.
## AWS CloudFormation Template
AWS CloudFormation is a method that allows you to launch service or application architectures using a predetermined template. Once a user fills in a set of pre-determined, you can have a fully functioning stack using AWS machines and services within merely minutes. For more on AWS CloudFormation, please read [here](https://aws.amazon.com/cloudformation/aws-cloudformation-templates/).

To that end, an RTBkit CloudFormation template has been developed to launch [an RTBkit demo stack](https://github.com/rtbkit/rtbkit/wiki/Demo-Stack) with the selection of a few settings. The demo stack is composed of all of the RTBkit components with a fixed price bidding agent connected to a mock exchange. Compilation ranges from 15-45 minutes depending on the machine that is chosen, after which a user can access a Graphite dashboard to monitor the health of their demo RTBkit instance. The cost of running the demo is the sum of the Amazon Elastic Compute Cloud (EC2) resources used and the Elasic Block Storage (EBS) storage used for the codebase and systems.

## Launching Demo Stack from AWS Console
Upon logging into the AWS Console, select “Create New Stack.”
![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/ad7c1a4e-f480-420f-ae84-f79aafe01265/CloudFormation%20Management%20Console-01.png)

When prompted to select a template, please choose to upload JSON file found [here](https://raw.githubusercontent.com/rtbkit/rtbkit/master/aws/rtbkitcore.json).
![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/9d6e9e0b-b9b8-4c32-98ae-f2fce8738fc1/CloudFormation%20Management%20Console-02.png)

After clicking Next, you will need to select or input the following information:
* Stack Name
* Admin Location (IP Address)
* InstanceType
* KeyName
* Subnet
* VPC
![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/d2c30036-a422-4435-83fb-cccabc969c65/CloudFormation%20Management%20Console-03.png)

In the next screen, you are able to specify tags for resources in your stack. This step is optional.
![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/28fc6a65-8fa8-408a-abfd-a7b29f8d943c/CloudFormation%20Management%20Console-04.png)

The final screen will show all of the configurations that you have selected. When ready, click on “Create” to launch your stack.
![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/ad9b39c5-7ea7-4ed1-abf8-9d30cca20b62/CloudFormation%20Management%20Console-05.png)

This will start compiling the RTBkit code and create all requisite directories & dependencies. It will setup an Amazon environment, which will include security groups, the instance, and the Ubuntu 14.04 server. On the server, it will install all the required system packages and other software dependencies (i.e. NGINX, Graphite/Carbon, Redis). It will check the source code for RTBkit and RTBkit-deps. After this, it will compile and configure the code base until it is ready for production. This entire process takes roughly 40 minutes on a machine with 16 cores, but can take 10-15 minutes when run on a machine with 32 cores. After the process is concluded, you will see the status of the stack turn to “CREATE_COMPLETE.”
![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/2fe5b3f3-3dbd-4a2a-b3e4-03e61ca25638/CloudFormation%20Management%20Console-07.png)

When the stack has been completed, you can verify the bid requests and the health of the mock bidder using the Graphite dashboard. You can access this dashboard by navigating to the IP Address produced in the AWS Console after the creation is completed. You can obtain a pulse of the following metrics:
* Bid Request Volume - The bid request volume coming from the mock exchange.
* Monitor - The number of bid requests that are being captured by the bidder. In a functioning stack that isn’t being load balanced, this should be roughly equal to the QPS displayed in the Bid Request Volume graph.
* Core Duty Cycles - The utilization rate of the various components of RTBkit -- essentially the fraction of time these components are processing vs. being idle.
* Timing - The timing of various components in RTBkit, in milliseconds
* Augmentors - The number of bid requests that are being augmented with additional information
* Pipeline: Filters - The number of traffic events that are passing through to the agent
* Pipeline: Bids - The number of bid responses the agent is sending back to the router

![](http://content.screencast.com/users/mnazir_datacratic/folders/Default/media/088b7168-71d0-4a51-837b-f07277c854a6/CloudFormation%20Management%20Console-graphite01.png)

## Next Steps
To upgrade this instance to production scale, there is additional guidance in the git documentation. In addition, you can pose questions to the [RTBkit discussion group](https://groups.google.com/a/rtbkit.org/forum/#!forum/discuss) or e-mail [info@datacratic.com](mailto:info@datacratic.com) for more information about our services.