There are two ways of releasing this Micro-service which directly relates to how the microservice is going to be used.

***
### Is this a product which is delivered to customers who have purchased a licence ?
* That means the customers install the product on their private infrastructure.
* Private Infrastructure could mean a Private Cloud or even bare metal of the customers choosing.<br>
The Release stages for this situation involves: <br>
  1. Change from Snapshot to Release.
  2. Package the distribution with additional artifacts like documentation or release notes.
  3. Publish the package to a [Binary Repository Manager](https://en.wikipedia.org/wiki/Binary_repository_manager) like Artifactory or Github.
  4. Increment the Snapshot in master to the next.
  5. Tag the released commit in git.
***
### Are we, the owners of the code providing a software as a service ?
* In that case we will use one of the many deployment patterns like say, Rolling Deployments.
* It means we will not only deploy the latest release of the application to our cloud provider, we will also start the application.<br>
The Release stages for this situation involves: <br>
  1. Change from Snapshot to Release.
  2. Create docker image.
  3. Push latest docker image to docker repository (or customers own Binary Repository Manager).
  4. Deploy the latest release of the application using one of the deployment strategies. Using the "Rolling Deployment" or "Canary Deployment" or "Blue Green Deployment" depends completely on the nature of the customers needs.
  5. The tool used in deployments will usually be something like a Jenkins pipeline running Kubernetes in order to deploy to the cloud provider like AWS or GCP etc.
  6. Increment the Snapshot in master to the next.
  7. Tag the released commit in git.
***
***
### Note:
Usage or Non Usage of Snapshots is also an important aspect to be considered in releasing software. This however, is a different discussion.