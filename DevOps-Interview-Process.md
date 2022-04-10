The aim of interviewing for devops is to assess a candidates knowledge on the following topics:

* Cloud Platform (Azure/AWS) 
* Cloud Platform Architecture
* Infrastructure provisioning
* CI/CD Technologies (Jenkins, Azure DevOps, Github Actions)
* Application and infrastructure pipelines
* Best practises
* Ability to assess pros and cons of a given technology and advise on which one best suits a particular use case
* Automation
* Candidate to demonstrate in depth knowledge of the related technologies or similar technologies that have similar concepts.

### Interview Structure:

**Cloud Architecture**

1.Ask the candidate to use a charting tool to describe the infrastructure that would be provided for the following:

* Geo redundant kubernetes cluster for hosting web applications over https
* Here we are looking to see :
* which components the candidate chooses
* Talk through what they have chosen and why,
* how they would configure it
* what things they take into consideration when configuring it this way
* what alternatives are available and
* what are the pros and cons of those alternatives
* We would expect that the candidate would suggest the following infrastructure or similar:
* AKS or AWS equivalent (or pure kubernetes)
* some kind of VNET 
* some kind of load balancer 
* potentially other things such as azure frontdoor, application gateway, api management)

**Networking**

2. Ask the candidate to describe what networking considerations they would make when provisioning the networking infrastructure for this particular solution.

Here we are looking to see 
* Would they use a VNET
* How would they organise subnets
* Are they thinking about on prem connectivity
* do they have knowledge of route tables and their purpose
* What networking infrastructure are they familiar with and how in depth is their knowledge on this infrastructure (Load Balancing, WAFs, NSGs, CDN Providers etc)

**Kubernetes**

3. next we would want to drill down on how the candidate would configure the implementation of kubernetes that they have choose 

* what ingress would they use 
* what other services would they run on the cluster (pod identity, secret driver of some kind etc)
* What networking they would use (kubenet azure CNI etc)
* What policies they would apply on a cluster and how they would apply these
* Any other security controls they would use 

**Infrastructure Provisioning**

4. Next we would want to see how they would provision the infra
We are expecting them to suggest using something like terraform, arm, bicep, cloud formation or any other infrastructure provisioning tool
then we want to understand

* why they have chosen this particular tool
* what the pros/cons are over using another tool.
* how they would automate this
* how they would configure a pipeline for it.
* what they would use on the pipeline to automate it 
* what things they would consider about structuring their repositories and pipelines

**Application Deployment**

5. next we want to understand how they would go about deploying applications to the infra structure they have provisioned
we are expecting the suggestion of tools such as kubectl, helm or other manifest based deployment method
we want to understand:

* what they would consider when setting up the pipeline (reusability, easy to use, security etc)
* what tools they would use and why 
* what other tools they could use and why they didn't choose to use them

**General Exploration**

The purpose of this section is to get a better overall feel for the candidates wider knowledge and is aimed around exploring what the candidate has worked on recently.

6. Ask the candidate what is something they have worked on recently 
Explore what their involvement was with the project they have chosen

* why they did things they way they did
* what did they enjoy about working with these technologies
* what they didn't enjoy
* what they would like to improve on the project given the chance