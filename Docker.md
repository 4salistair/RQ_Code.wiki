Two lines of code in the Terminal on the GCP VM machine are required to run Jenkins (Jenkins also encountering an issues with limited disk space, as per the Jenkins article this needs to be migrated, to a GCP native environment).

Okay any hows...

It seems that there are two containers one running Jenkins the other access the Volume that sustains the data.

First we need to rm remove Jenkins master container "sudo docker rm nnnnn" where nnnn is the id for the containter. Find this by running "sudo docker ps" or "sudo docker ps -a" if there are no containers running. 

Run the container with...

"sudo docker run -p 8080:8080 -p 50000:50000 --name=jenkins-master --volumes-from=jenkins-data -d jen
kins"

TBH I don't understand this but it works need to dig into this in dues course added to the back log.