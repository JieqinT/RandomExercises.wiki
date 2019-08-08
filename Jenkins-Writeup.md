## Continuous Integration
### Table of contents

1. Introduction
2. Installation
3. YAML file configuration
4. Thoughts


### Introduction

#### What is it?
Continuous Integration is a development practice whereby every so often (frequency is modifiable), build(s) are verified automatically, allowing developers in the team detect problems before it's entered the main (master/develop) branch.

#### Which Continuous Integration did we use and why?
Initially when we first started, we used Travis CI, since it was endorsed by GitHub and was included in the Student Education Pack.

The GitHub Student Education Pack consist of many useful applications that may help students kickstart their software development journey. On top of that, being a student gives us advantages when using GitHub because we are given free Pro accounts (renewable every year so long as we are students).

But because the Visual Studio project we are using requires Visual Studio 2017 (v141) toolkit, each build on Travis CI requires us to use choco to install `windows-sdk-10-version-1809-all`. As such, each build takes close to 10 minutes, and all we did back then was to build in Release and Debug. 

Because it was running on a server hosted by Travis CI, we are unable to install the toolkit ourselves. After messing with it, posting on forums etc for a few weeks, I decided that it's too slow for it to be useful. 

So I found Jenkins as a replacement. The main difference between Jenkins and Travis CI is that Jenkins is installed on my own computer. Travis CI is hosted on a server I do not own. 

#### When does Jenkins run a build?
The way we set it up, Jenkins runs a build when one of two things happen.

1. A pull request is submitted to push into the main branch (develop)
2. A branch named 'sanity-*' (eg, `sanity-hotfix322`

> I used to let Jenkins run every commit into every branch, but it proves too taxing for my computer at home, so I decided to tone down the checks.

#### How does Jenkins help us?
Every time Jenkins run a build, it does this in two branches, running in parallel

1. Branch 1
    1. Build the Visual Studio project in **Debug**
    2. Run the game in Editor Mode
    3. Run the game in Gameplay Mode
2. Branch 2
    1. Build the Visual Studio project in **Release**
    2. Run the game in Editor Mode
    3. Run the game in Gameplay Mode

If at any point a component failed, it'll be done 2 more times just in case. 

For example, If 2.1 fails, it'll re run 2.1 **and** 1.1 again. 

Once a build is succesful, Jenkins will send a status check report to GitHub, and a tick will be placed beside the commit. 

Otherwise, a cross will be placed beside the commit. On top of that, merging into the main branch will be blocked so long the latest commit in that branch fails Jenkins check. 

### Installation

#### Things to do first
1. [Jenkins](https://jenkins.io/download/)
    * I've installed the **Windows** version
2. Go through the setup process

#### Configuring Jenkins
> Things you need to change are listed below. The rest are optional

1. Plugin Mangaer
    * Install these
        * Blue Ocean
        * Build Timeout
        * Git Parameter Plug-In
        * MSBuild Plugin
        * Pipeline
        * Pipeline: GitHub Groovy Libraries
        * Purge Build Queue Plugin
        * Slack Notification Plugin
            * If you want to integrate Slack for notification
        * Workspace Cleanup Plugin
2. 'Configure System'
    * 'Maven Project Configuration'
        * \# of executors
            * Previously when I was building every commit in every branch, it was 10. Now i've reduced to 2.
        * The rest of the configuration is only if you have multiple computer running Jenkins such that it can operate like a farm. 
    * 'Jenkins Location'
        * Jenkins URL
            * You may choose to have this so that you can view statuses for Jenkin's build outside your home network. But this is optional.
            * If you choose to do this, 
                * It's best to have a static IP and have an application like Dynamic DNS Update Client (DUC) to keep track of your public IP
                * Otherwise, just find your public IP address (do note that periodically your service provider will issue you a new IP, and your public access will be voided because of this)
                * Expose a port via your Router
                * enter '[URL]:[PORT]' here
    * GitHub
        * GitHub Servers
            * Name : '[ANY NAME WILL DO]'
            * API URL : 'https://api.github.com'
            * Credentials
                * Click '**Add**'
                * Select your Jenkins Item
                * Select '**Secret Text**' as Kind
                * Paste API Key in Secret
                    * You will need to generate an [OAuth token](https://github.com/settings/tokens/new) from GitHub and register with these scopes
                        * admin:repo_hook
                        * repo 
                        * repo:status
3. Global Tool Configuration
    * Git
        * Name : Windows GIT
        * Path to Git executable : 'C:\Program Files\Git\cmd\git.exe'
            * Note that your path may vary.
    * MSBuild
        * Name : MSBuild 15.0
        * Path to MSBuild : '[...]\Microsoft Visual Studio\MSBuild\15.0\Bin\'

#### Creating a Jenkins Item
1. Click '**New Item**'
2. Give the item a name
    * I used my project name as the item name
3. Click '**Multibranch Pipeline**'
4. Specify the path to the script for the Jenkinsfile (the YAML file that will contain the configuration of your checks)
    * I used `.jenkins_config` as my YAML file
        * I placed that file in the root of my GitHub project. If you do not want to place that file in root, specify the path.
5. Click '**Add source**'
6. Select '**GitHub**' from the list
7. Create a GitHub Credential
    1. Click '**Add**'
    2. Select your Jenkins Item
    3. Enter your GitHub Username and Password
    4. Click '**Add**'
8. Fill in your GitHub link into '**Repository HTTPS URL**'
    * It'll be in the form of 'https://github.com/[USERNAME]/[PROJECT]'
9. Click '**Validate**'
    * Make sure you see the message 'Credentials ok. Connected to [URL]'
10. Modify the behavior
    * Click '**Add**'
    * Select from the list.
    * Modify till you deem fit.
    * Here's my configuration
        * Within Repository
            * Discover pull requests from origin
                * Merging the pull erquest with the current target branch revision
            * Filter by name (with wildcards)
                * Include '*'
                * Exclude 'no-ci*'
        * General
            * Clean after checkout
11. Click '**Save**'

#### YAML file configuration
> Refer to [Jenkins Official Documentation](https://jenkins.io/doc/) but here's the basics and how I set it up
```YAML
pipeline {
    agent any
    options { 
        parallelsAlwaysFailFast()
        quietPeriod(15)
    }
    stages {
        stage('Setup') {
            steps {
                bat 'touch .testrun' // Tells my project that Jenkins is running this build
            }
        }
        stage('Build') {
            options { retry(3) } // Retry a total of 3 times if it fails
            steps {
                parallel (
                    "Release" : {
                        bat "\"${tool 'MSBuild'}\" Fire_Engine.sln /m /v:minimal /t:Clean;Build -p:Configuration=Release;Platform=x64;WarningLevel=4"
                    },
                    "Debug" : {
                        bat "\"${tool 'MSBuild'}\" Fire_Engine.sln /m /v:minimal /t:Clean;Build -p:Configuration=Debug;Platform=x64;WarningLevel=4"
                    }
                )
            }
        }
        stage('Editor Mode') {
            options {
                timeout(time: 10, unit: 'MINUTES') // If runs > 10 minutes (infinite loop, etc) timeout and abort
                retry(3)
            }
            steps {
                parallel (
                    "Release" : {
                        // Wait until game finishes what it's doing
                        bat 'START /WAIT Bin/WheresMyMummy.exe'
                        // Runs in shell. When my project creates a file .okay_editor, it means the engine runs successfully with no crashes or issues anywhere
                        // Else, print the error
                        sh 'if [ ! -f .okay_editor ]; then echo "ERROR!" >> .log_editor; cat .log_editor; exit 1; fi'
                    },
                    "Debug" : {
                        bat 'START /WAIT Bin/WheresMyMummyD.exe'
                        sh 'if [ ! -f .okay_editorD ]; then echo "ERROR!" >> .log_editorD; cat .log_editorD; exit 1; fi'
                    }
                )
            }
        }
        stage('Gameplay Mode') {
            options {
                timeout(time: 10, unit: 'MINUTES') // If runs > 10 minutes (infinite loop, etc) timeout and abort
                retry(3)
            }
            steps {
                parallel (
                    "Release" : {
                        bat 'touch .gameplaymode'
                        bat 'START /WAIT Bin/WheresMyMummy.exe'
                        sh 'if [ ! -f .okay_play ]; then echo "ERROR!" >> .log_play; cat .log_play; exit 1; fi'
                    },
                    "Debug" : {
                        bat 'touch .gameplaymodeD'
                        bat 'START /WAIT Bin/WheresMyMummyD.exe'
                        sh 'if [ ! -f .okay_playD ]; then echo "ERROR!" >> .log_playD; cat .log_playD; exit 1; fi'
                    }
                )
            }
        }
    }
    post {
        aborted {
            notifySlack("ABORTED")
        }
        failure {
            notifySlack("FAILURE")
        }
    }
}

def notifySlack(String buildStatus = 'STARTED') {
        // Build status of null means success.
        buildStatus = buildStatus ?: 'SUCCESS'
        def color
        if (buildStatus == 'SUCCESS')		color = '#BDFFC3'
        else if (buildStatus == 'ABORTED')	color = '#494949'
        else if (buildStatus == 'FAILURE')	color = '#FF9FA1'
        else					color = '#FFCD9F'
        def msg = "*${buildStatus}*: Build <${env.BUILD_URL}display/redirect|#${env.BUILD_NUMBER}> (<https://github.com/[YOUR_USERNAME]/[YOUR_GITHUB_PROJECT]/commit/${env.GIT_COMMIT}|${env.GIT_COMMIT.take(7)}>) of `${env.JOB_NAME}` completed in ${currentBuild.durationString}"
        slackSend(color: color, message: msg)
}
```