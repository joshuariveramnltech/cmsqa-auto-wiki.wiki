<center><img src="https://about.gitlab.com/images/ci/ci-cd-test-deploy-illustration_2x.png" alt="gitlab1"/></center>

## Table of Contents:
* [Introduction](#introduction:)
* [What is CI?](#what-is-ci?)
* [What is CD?](#what-is-cd?)
* [Server Setup](#server-setup:)
  * [Layout](#layout:)
  * [Installation](#installation:)
    * [Prerequisites](#prerequisites:)

## Introduction:
In the context of CI/CD(Continuous Integration/ Continuous Delivery/Deployment) having test automation builtin the process really eases the job.  
With this in mind we have decided to implement a web application that has builtin CI/CD which is [GitLab](https://about.gitlab.com/).

### What is CI?
**Continuous Integration** is the practice of integrating code into a shared repository and building/testing each change automatically, as early as possible - usually several times a day.

### What is CD?
**Continuous Delivery** adds that the software can be released to production at any time, often by automatically pushing changes to a staging system.
**Continuous Deployment** goes further and pushes changes to production automatically.

## Server Setup:
### Layout:
<center><img src="https://lh3.googleusercontent.com/V0MVUF1TMhy6bZv6LK1BBAkVuS0j9SGXm2y1ygoItKCbpdtDBngpcWPbE66tgJO319n0XfFeE3hNsV-R_Ryp9VC8n4mSfOeabG10pDSN0GcVhv7D4ABL55zPXQY4JSUSCpYANG92GOeI8vxBzma9FLoxpmndArbYTLG3ExTfkdVyuxFya58j25aphMsHAIG2AnIySoDVDBDdNYb0_sDMPg3xIggTuSDEDuV6AREVkLqezMBO7btG8Y6vQQgIbW9gDbbMqI2xQdc9htSPY-8mYtRIiuBLBPCES2ihn1BvS7zSdLh8nZi8uCsqZvF2YBtRRPrix8m7BjOOtaHnuhN3HnP8oJPBSEq9hM02LYtK2NLZ3bcR7WRfjC_fstwLkCj3cb6GRYDgn-1Bz3KvXmFsJlmvNEOJtwtzRZNbvfc4VGc7ga8Ndv32hlNOhBksMbkwDZCAPbMdAxd3hrYTsfPEDJTaq_KdFl2qAHAl5TRfpGwf75EA0FwLTTv3YmoY0H_k1FPk_79K0aToT-axPb1sZz0Hq4F4xUXhdi_6XLGyJ0uoNvaeQ0f_rEvkdKl0PgawWhoH8ApVRAotkV2Q33iu2n1ssvkHWxZVJRodp2nXLBCCtT-ihFFZKi6oC1g7qK1idzwsqTSjU-eyGE4-u6xPIOXv81YHkJexRWdhczvDyWNAMfeCYd9xMUACfYlhxho731Q0bMEt8L5mAnKErcosKvpsQpyYuVFsGDQNfQjKU27MdBM=w1080-h529-no" alt="layout"/></center>

* **GitLab Test Server** - is the gitlab server that manages which runner will run a specific job.
* **Job Runners** - are the machines/executors/workers that is tasked to a specific job designated by the __GitLab Test Server__. After a job is executed, the runner reports back to the server to return the results of the job.
* **Device Farm** - is made up of a HOST with multiple devices connected, be it emulator or an actual device.
  * **Device Host** - The one providing the port for the job runner to connect and run job to a specific device.
* **Client** - a registered user of the GitLab server, could be an admin or a normal user.

### Installation:
### Prerequisites:
* Linux Machine with at least 4GB of RAM.

### Setup:
#### Installing Gitlab:
First lets install the necessary packages required for the installation by running the following commands on a terminal:
```bash
sudo apt-get update
sudo apt-get install openssh-server postfix -y
```

After the installation, you can now download Gitlab, There are basically two or more ways to install any package in a Linux Operating System namely source installation, adding repo list and installing a Debian package as Ubuntu 18.04 is a new release we try installing a Debian package after downloading it from the official site.

> [Here](https://packages.gitlab.com/gitlab/gitlab-ce) is a link to the official directory of gitlab CE releases.

After choosing which gitlab version you want to install, simply copy the link to the package and download it using wget.
```bash
wget --content-disposition https://packages.gitlab.com/gitlab/gitlab-ce/packages/ubuntu/bionic/gitlab-ce_12.4.0-ce.0_amd64.deb
```
> where: **ubuntu/bionic/** is the OS version, **gitlab-ce_12.4.0-ce.0_amd64.deb** is the package we want to install.

After it finishes downloading. We can now install it by running:
```bash
root@cmstestserver:~$ dpkg -i gitlab-ce_12.4.0-ce.0_amd64.deb 
Selecting previously unselected package gitlab-ce.
(Reading database ... 129212 files and directories currently installed.)
Preparing to unpack gitlab-ce_12.4.0-ce.0_amd64.deb ...
Unpacking gitlab-ce (12.4.0-ce.0) ...
Setting up gitlab-ce (12.4.0-ce.0) ...
It looks like GitLab has not been configured yet  skipping the upgrade script.
.
. 

Thank you for installing GitLab!
GitLab was unable to detect a valid hostname for your instance.
Please configure a URL for your GitLab instance by setting `external_url`
configuration in /etc/gitlab/gitlab.rb file.
Then, you can start your GitLab instance by running the following command:
  sudo gitlab-ctl reconfigure
```
> where: gitlab-ce_12.4.0-ce.0_amd64.deb is the package we downloaded.

Reading from output given after we installed gitlab, we are prompted to configure the URL for the Gitlab by editing the gitlab.rb file.
```bash
root@cmstestserver:~$ nano /etc/gitlab/gitlab.rb
## GitLab URL
##! URL on which GitLab will be reachable.
##! For more details on configuring external_url see:
##! https://docs.gitlab.com/omnibus/settings/configuration.html#configuring-the-external-url-for-gitlab
external_url ' http://cmstestserver' 
```

For our changes to apply on gitlab, run the command:
```bash
root@cmstestserver:~$ gitlab-ctl reconfigure
```

We now have successfully installed gitlab on your Linux Machine.

You can visit Gitlab by opening your browser and navigating to __http://ip-address__ or __http://url-you-set__