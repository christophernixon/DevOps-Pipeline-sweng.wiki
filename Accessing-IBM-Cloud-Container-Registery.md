Instructions on how to access our test deployment of our application to IBM's Cloud Container Registry Service.

1) [Create a free IBM cloud account](https://cloud.ibm.com/registration).
2) [Install the IBM cloud Command Line Interface (CLI)](https://cloud.ibm.com/docs/cli?topic=cloud-cli-getting-started).
For MacOS/Linux:
```
curl -sL https://ibm.biz/idt-installer | bash
```
For Windows:
```
[Net.ServicePointManager]::SecurityProtocol = "Tls12, Tls11, Tls, Ssl3"; iex(New-Object Net.WebClient).DownloadString('https://ibm.biz/idt-win-installer')
```
3) Install docker. Here are [instructions for installing on macOS](https://docs.docker.com/docker-for-mac/install/), [instructions for installing on windows](https://docs.docker.com/docker-for-windows/install/) and [instructions for installing on linux](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

4) Login to the IBMcloud CLI: `ibmcloud login`. This will require the email and password used to set up the account.  
5) Run the following command from the root of our project:
```
docker run -v ${PWD}:/app --rm registry.eu-gb.bluemix.net/sweng_devops/test_deploy:1
```
This pulls the docker image called `test_deploy` from the _Container Registry_ `sweng_devops`, removes the container when it stops running: `--rm`, and starts the container. 

A `-d` option can be added after the `--rm` to run the container in 'detached' mode, so you will still have control over the terminal.