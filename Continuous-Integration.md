# Continuous Integration (with Jenkins)

Currently, IBAMR uses a self-hosted Jenkins instance to track pull requests to the GitHub repository as well as the  master branch. 

This document's purpose is to serve as a starting point for IBAMR developers who are responsible for maintaining and extending the functionality of our current continuous integration system.

> Please send any questions about this document or report any errors to 
> ibamr-dev@googlegroups.com 

# Contents
* [About Jenkins](#about-jenkins)
* [Getting started](#getting-started)
* [Future Goals](#future-goals)
* [File Permissions](#file-permissions)
* [Additional resources for working with remote server](#additional-resources-for-working-with-remote-server)
* [Creating and maintaining test environments](#creating-and-maintaining-test-environments)
* [Execute tests](#execute-tests)
* [Generate test reports from unit tests](#generate-test-reports)
* [Email options](#email-options)
* [Trigger jobs](#trigger-jobs)
* [GitHub Pull Request Builder Plugin](#github-pull-request-builder-plugin)

## About Jenkins
Jenkins is an open source project with a great proliferation of plug-ins. Chances are, if you wish there was a feature, someone has already created a plug-in to provide it.

The official Jenkins documentation is hosted at: [https://jenkins.io/doc/](https://jenkins.io/doc/)

Jenkins has a user account on both the server it runs on, as well as GitHub. 

You can ask jenkins to re-run tests on the pull requests by commenting several [key phrases](#key-phrases).

**retest this please** -- runs all jobs

**gcc test**           -- runs jobs using gcc compiler

**llvm test**          -- runs jobs using llvm compiler

**opt test**           -- runs optimized build job

## Getting started

The best way to start learning about Jenkins is to read some tutorials. [Here is one to start with!](https://www.edureka.co/blog/jenkins-tutorial/)

Once you have a rough idea of how Jenkins works and you have access to Jenkins (see current user with admin privileges on Jenkins to set up a user account for you), go to the main dashboard. This is where you can see what jobs are running at any given time.

![dashboard](https://docs.google.com/drawings/d/1vxtHsAWyiCsCLmME_1RVXyxN_LOoGf_UvHHcTwc3tIg/pub?w=903&h=260)

If you navigate into the folder `TestFolder`, this is a great place to try setting up a job of your own. Set up a toy project on GitHub and test out whatever configuration you are learning about. If you need access to the "jenkins bot" @jenkinsbot1024, you will need to contact the UNC based development team.

[Here is a `hello world` style tutorial](http://www.tutorialspoint.com/jenkins/jenkins_setup_build_jobs.htm) for creating you first Jenkins job.

## Future Goals
#### Use .yml files to define jobs
This would put our job definition under version control, and minimize cost of potential server outage.

* [Convert XML job definitions to YAML](https://github.com/ktdreyer/jenkins-job-wrecker)
* [Jenkins Job Builder](https://docs.openstack.org/infra/jenkins-job-builder/)

#### Use containerization to isolate job environments
Have "master" Jenkins spin up "worker" Jenkins in containers (i.e. Docker) to isolate jobs from each other

* [Docker tutorial](https://www.edureka.co/blog/docker-tutorial?utm_source=blog&utm_medium=left-menu&utm_campaign=jenkins-tutorial)

## File permissions
1) Since Jenkins is its own user, if you want to be able to access the files it generates in each job's workspace, you need permission!

2) Since Jenkins is its own user, if you want Jenkins to be able to read/execute (yes, shared libraries are need `execute` permission to be used) the files you create, it needs permission!

In short, at the beginning of each Jenkins `Execute Shell` there is the line `umask 000`. This takes care of #1.

After you do download, build, write, or in anyway create files that Jenkins will need access to, if it only needs `read` permission `chmod 0744` will do, `chmod 0755` will make it readable and executable (necessary for shared libraries), taking care of #2.

[File permission calculator](http://permissions-calculator.org/)

## Additional resources for working with remote server
To be able to visit the Jenkins UI in your browser or `ssh` into the server, you must be on UNC campus or connected via the [UNC VPN](https://help.unc.edu/help/vpn-installation-and-clients/)

Occasionally you may need to copy files back and forth from the remote server to your machine or the other way around. `scp` is your friend for this activity: [example syntax for scp](http://www.hypexr.org/linux_scp_help.php)

To make it fast and easy to `ssh` into the server, you can set up your `$HOME/.ssh/config` in such a way that you can access the server by simply invoking `ssh name_you_decide`
```
cd $HOME
mkdir -p .ssh # create the directory if it does not allready exist
vim .ssh/config
```
Then, in that file, type:
```
Host     name_you_decide
HostName hostname.unc.edu # replace this with real domain
User     your_onyen
```

## Creating and Maintaining Test Environments
The current system for the Jenkins jobs to build IBAMR in different "environments" is rather rudimentary. Possible improvements are myriad, and include the [use of containers](#use-containerization-to-isolate-job-environments).

Currently, the way this is done is by building all dependencies with a certain set of compilers and flags in the exact same tree structure, just with a different root. So in the Jenkins job, the build script can set ```export HOME=/srv/sfw``` to use the libraries built with the GNU compilers, or ```export HOME=/srv/LLVM_sfw``` to use the libraries built with the LLVM (clang/clang++) compilers. 

See below for how the two different "environments" are mirrors of eachother:

```
LLVMsfw/
├── ibamr
│   ├── IBAMR
│   └── ibamr-objs-dbg
├── linux
│   ├── boost
│   ├── googletest
│   ├── gsl
│   ├── hdf5
│   ├── libmesh
│   ├── openmpi
│   ├── silo
│   └── zlib
├── petsc
│   ├── 3.6.3
│   ├── 3.7.2
│   └── petsc-master
├── samrai
│   └── 2.4.4
└── tarballs
sfw/
├── deleeke-petsc
│   ├── bin
│   ├── config
│   ├── include
│   ├── interfaces
│   ├── lib
│   ├── share
│   ├── src
│   ├── systems
│   └── tutorials
├── experiment
│   ├── cpp
│   ├── CPPtest
│   ├── IBAMR
│   └── ibamr-objs-dbg
├── ibamr
│   ├── IBAMR
│   └── ibamr-objs-dbg
├── linux
│   ├── blitz
│   ├── boost
│   ├── eigen
│   ├── googletest
│   ├── gsl
│   ├── hdf5
│   ├── libmesh
│   ├── openmpi
│   ├── silo
│   └── zlib
├── petsc
│   ├── 3.6.3
│   ├── 3.7.2
│   └── petsc-master
├── samrai
│   └── 2.4.4
└── tarballs

```

## Execute Tests
Currently, in the `Build` portion of the job configuration, there is an `Execute Shell` step. Here, each job defines environment variables that determine, for example, what `$PETSC_DIR` the job will use. In this way, we can run multiple jobs in different environments with the same test script.

Pull request jobs execute the shell script named `.jenkins_quicktest`
The jobs that run during the night run a script named `.jenkins_fulltest`

The purpose behind having two different scripts is that we want *quick* results from pull request tests! But, by definition, they are less thorough. So we run `.jenkins_fulltest` overnight so it can run long-running tests.

Note: Jenkins must have permission to execute these files! It also must have permission to read any other files it uses. 

## Generate Test Reports
[See the `output` section from the documentation on IBAMR tests](https://github.com/IBAMR/IBAMR/wiki/Tests-for-IBAMR#output)

## Email options
The [email extension plugin](https://wiki.jenkins-ci.org/display/JENKINS/Email-ext+plugin) allows jobs to email the user that broke the build a copy of the build log.

## Trigger Jobs
There are several ways to trigger jobs in Jenkins. 
1) Polling -- Instead of getting notified by the host for the git repository, Jenkins can poll the repository on a user-specified schedule to check for changes
2) Webhooks -- This is how we have the Pull Request jobs set up. GitHub notifies Jenkins that a change has been made.
3) Schedule -- Similar to scheduling a `cron` job, under `Build Triggers` one can select the option to `Build periodically` More info: [How to schedule jobs in jenkins](https://stackoverflow.com/questions/12472645/how-to-schedule-jobs-in-jenkins)
![Schedule Jobs](https://docs.google.com/drawings/d/1aHoY0-puscHgc7PpLmeHxwuKLtMbprUi0cELxvC96is/pub?w=960&h=720) 

## GitHub Pull Request Builder Plugin

These instructions are for setting up the GitHub Pull Request Builder Plugin from a clean install of Jenkins.
If you allready have the plugin installed, jump to: [setting up a new job](#create-a-job-in-jenkins-to-monitor-and-test-the-pull-requests-for-your-github-repository)

#### Section Contents
* [Server Setup](#server-setup)
* [Install Github Pull Request Builder Plugin](#install-github-pull-request-builder-plugin)
* [Create GitHub user on Jenkins](#create-github-user-on-jenkins)
* [Set up GitHub Pull Request Plugin](#set-up-github-pull-request-plugin)
* [Set up the GitHub repository](#set-up-the-github-repository)
* [Create a new Jenkins job using GHPRB](#create-a-job-in-jenkins-to-monitor-and-test-the-pull-requests-for-your-github-repository)
* [Additional Resources](#additional-resources)

## Server Setup
* Have your system administrator setup Jenkins on a server to which you have ssh access. This document assumes they also create your user account and set up the proxy so you may access the Jenkins UI via your web browser.

* Set up any dependencies you may have for building your software project on the server, and ensure that the Jenkins user will have access to the directories in which they reside. (i.e. proper use of `umask` and `chmod` to set file permissions such that the Jenkins user has read,write, and execute permission)

* This server must be visible to github -- one way you can achieve this if the server is behind a firewall is to whitelist github ip's. (Resource:  https://help.github.com/articles/what-ip-addresses-does-github-use-that-i-should-whitelist/ )

* You will need to create a GitHub user account for Jenkins. (ex: `jenkins_github_bot`) This will also require you to create an email account for Jenkins. Save these usernames in a secure location.

## Install Github Pull Request Builder Plugin
Navigate to the web address at which your Jenkins instance is hosted. Login and click on `Manage Jenkins`  from your main view.

Now click on `Manage Plugins`. You must install the `Git plugin`, `GitHub plugin`, and the `GitHub Pull Request Builder` plugins. There are many plugins that have similar names, but these are the exact names of the ones you need. It may suggest that you also update other plugins and will prompt you to restart Jenkins.

## Create GitHub user on Jenkins
When GitHub sends its POST requests to Jenkins, in order for Jenkins to receive it must both be able to access the server from the web, but also have "read" privileges to Jenkins itself. This can be accomplished in multiple ways, and the following is one way.

From the main screen, click on `Manage Jenkins`, then scroll down to find and click on `Manage Users`. Create a user named `github_jenkins_user` or whatever you deem appropriate and save this username and password in a secure location.

Starting again at the main screen, click on `Manage Jenkins`, then `Configure Global Security`. Assuming `Enable security` is checked, there is a section where you can select `Matrix-based security`. In the `Overall` section of the grid that appears, allow your `github_jenkins_user` user to have `Read` privileges (and no other).

## Set up GitHub Pull Request Plugin 
From the main screen, click on `Manage Jenkins`. Then click on `Configure System`. 

Assure that under `Jenkins Location`, that the `Jenkins URL` field is filled out with the URL at which you can view the Jenkins main screen from a web browser. 

In the `System Admin e-mail address`, allow Jenkins to send emails by filling out this field with `jenkins@examplehostname.com`.

Under the `GitHub` heading, there are several things you must do. Firstly, in the `API URL` make sure it says `https://api.github.com`.

Then click on any `Advanced Options` buttons you may see to reveal the option `Manage additional GitHub action`, where you will find the option `Convert login and password to token`. Use your `jenkins_github_bot` username and password (for GitHub) to create a token. 

You may need to save your changes and come back to the `Manage Jenkins` page for these changes to propagate. Then come back to the `GitHub` heading and under the `GitHub Server` area there is a field named `Credentials`. Select the now-available option that is described as something like `auto generated token credentials for jenkins_github_bot`. You may now test your credentials from this view. 

Make sure the `manage hooks` check-box immediately below this area is selected.

Under `E-mail Notification`, in the `SMTP server` field, write `localhost`.

Under `GitHub Pull Request Builder`, ensure that the `GitHub Server API URL` field also says `https://api.github.com`. 

In this same area, in the `Credentials` field, add and use the credentials with the Jenkins GitHub user name (ex: `jenkins_github_bot`) and password. 

Click on any `Advanced options` buttons you may see and make sure the 	`Use comments to report results when updating commit status fails"` and `Use comments to report intermediate phases: triggered et al` check boxes are selected. You can also view and edit the key phrases here that you will use to trigger builds or skip builds on GitHub.

Save all your changes.

## Set up the GitHub repository
*This section assumes you have a repository in mind for using this feature, and that you are an administrator for this repository. If you are using one computer to set this up, this stage will require logging in and out of several accounts repetitively, so you may elect to work on two machines in tandem if that is an easy option (but by no means necessary).*

Go to your GitHub repository URL. Under `Settings` go to `Collaborators & teams`. Add your `jenkins_github_bot` as a collaborator and give this user Admin privileges. This is necessary because Jenkins will modify the webhooks we setup once it has established a connection.

You will need to login to your `jenkins_github_bot` webmail that you created the `jenkins_github_bot` account with (I used gmail). There you will find an email with instructions on how to accept this invitation to be a collaborator. 

Back on your GitHub repository page, in your personal administrator account, again in the `Settings` tab, go to `Webhooks & services`. 

Under `Add service`, add the `Jenkins (GitHub plugin)`.

Navigate to the detailed view of this webhook's setup, where you will find the `Jenkins hook URL` field. Here (with your correct hostname and credentials) enter 

`github_jenkins_user:password@https://examplehostname.com/github-webhook`

Make sure `Active` check-box is selected. Update the service. You may also test the connection from this view.

Now, again, in `Webhooks & services`, Under `Add service`, add the `Jenkins (Git plugin)`.

Navigate to the detailed view of this webhook's setup, where you will find the `Jenkins hook url` field. Here (with your correct hostname and credentials) enter 

`github_jenkins_user:password@https://examplehostname.com/`

Make sure `Active` check-box is selected. Update the service. You may also test the connection from this view.

At some point once this connection has been established you will notice that Jenkins creates some new items under the `Webhooks` section in the `Webhooks & services` view.

## Create a job in Jenkins to monitor and test the pull requests for your GitHub repository
*All your pull requests will be built under this job, in one workspace. It is managed separately from any other jobs you may be running.*

From the main view in Jenkins, select `New Item`.
Enter a suitable name for your job (ex: `MyRepo_Pull_Request_Builder`).
Select `Freestyle Project` and click `OK` at the bottom of the screen.

You will then immediately be taken to the job's `Configure` page, that you will be able to modify at any later time by going to your job's view and clicking the `Configure` option.

Here there are many options, not all of which I will cover as there are many factors that will influence your decisions. 

In order to enable the GitHub Pull Request plugin, it is necessary that you do the following:

Under `General`:
* Select  `GitHub project` and provide URL for repository (**without** .git ending)

Under `Source Code Management`:
* Select `Git` and provide URL for repository (**with** .git ending)
* Select your `jenkins_github_bot` credentials that you provided earlier
* Under `Advanced`, find the `Refspec` field and provide exactly`+refs/pull/*:refs/remotes/origin/pr/*`
* In the `Branch Specifier` field provide `${sha1}`.

Under `Build Triggers`:`
* Select `GitHub Pull Request Builder`
* In the `Admin list` provide the **GitHub** usernames for individuals whom you would like to be "trusted" by Jenkins to build any pull requests they provide or approve for testing.
* Select the `Use github hooks for build triggering` check-box

#### Key Phrases
*The use of key phrases is optional*
Under `Build Triggers`:
* In the text box next to `Trigger phrase` you can put a phrase, that if put in the comment on a pull request, will trigger a build.


Under `Build Environment`:
* Select `Set GitHub commit status with custom context and message (Must configure upstream job using GHPRB trigger)` (There are some options here you may want to customize)

Under `Build`
* Select `Add build step` and select `Set build status to "pending" ...`

Save your changes! You may need to wait a few minutes for everything to settle out.

To test already extant pull requests you must manually trigger a build, and this did not work perfectly for me. Future pull requests should trigger a build without a problem, though.

## Additional Resources
- Pull Request Builder wiki:  
https://wiki.jenkins-ci.org/display/JENKINS/GitHub+pull+request+builder+plugin

- YouTube screenshot tutorial on setting up Jenkins on AWS EC2 instance : https://youtu.be/1JSOGJQAhtE

- Older tutorials on setting up Pull Request Builder Plugin (some information outdated) 
http://jakubstas.com/github-and-jenkins-pull-request-checking/
http://brknthmb.com/post/75173073594/jenkins-using-the-github-pull-request-builder