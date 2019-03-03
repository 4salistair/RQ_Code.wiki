Okay so Jenkins is running on a docker on a VM in GCP. It seems that this may have been a little rash I discovered that there is a Docker facility inherent on GCP.

see [https://cloud.google.com/cloud-build/docs/quickstart-docker](see GCP documentation ) this would saved time have, also would lead into the being a about to use Kubernetes to manage orchestration, (load managing and deployment I think). I learnt that https://helm.sh/ is the package manager for Kubernetes. 

It would be a good ideas to migrate the Jenkins instance from the Ubuntu VM onto the native GCP prevision. Not a priority.

However learn a a bit about how GIT / GIT HUB / JENKINS / GCP (data bucket).

A webhook in GITHUB flags to Jenkins that there has been a change, this a PUSH to GCP is required.

However a User account with sufficient control on the GCP platform is require.
API Credentials is where this is set up, then credentials in Jenkins are set using the JSON key produced in GCP. These Credentials are referenced in the post build section of the job in Jenkins.



