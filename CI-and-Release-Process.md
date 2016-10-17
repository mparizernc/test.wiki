## Overview
This wiki describes the continuous integration (CI) and deployment configuration of the OZP projects, as well as our Release process.

All OZP projects are configured for continuous integration and deployment, meaning that each push to certain centralized branches on GitHub trigger an automatic build, test, and deployment of the corresponding project(s). Repos follow the standard feature branching model whereby master is the latest release candidate and releases are simply tags on master. Developers create a new feature branch for each unit of work, then merge that feature branch to master upon completion via a Pull Request in GitHub. 

## Release Process
In general, our release process flow is as follows and runs every Wednesday:

1. look at the repos in GitHub and ensure the necessary PRs have been merged in there should be no open pull request
1. create two new tags in each desired repo (after bumping an appropriate version number and updating the changelog, if applicable). One tag is for Jenkins jobs ("release/x.y.z") and one is semver compliant (see the Details section below)
1. after pushing these new tags, jenkins should automatically execute the *-latest and *-release jobs for each modified repo. IMPORTANT: sometimes this doesn't work right - before going further, double check that:
  each *-latest and *-release job did indeed run (and complete successfully) by looking at the Last Success timestamp in Jenkins
  each *-release artifact has a version number that corresponds with the latest release. if it does not, manually build the job again
4. after ensuring that all jobs have run successfully and that the release artifacts have correct versions associated with them, do a sanity check by browsing to both ci-latest and ci-release - click on a few things to load center, hud, and webtop. For a more complete test, add the Location Lister and Location Viewer apps to Webtop and make sure they work properly
5. if everything looks good, enable the "trigger-release" job in jenkins and manually build it. then disable the job again to avoid accidental releases. The ADV folks have a script that runs and polls the status of this particular Jenkins job - if it sees an update, it will run a script (https://github.com/ozoneplatform/dev-tools/tree/master/ozp-artifact-downloader) that will download all of the newest release artifacts.

### Details
If you're doing this for the first time:
Install node.js on your box. This is only necessary to run the gulp/grunt commands to generate the changelog, so most versions of node should work ok. Now create a new directory and clone each of the OZP repos:
* ozp-center
* ozp-hud
* ozp-webtop
* ozp-help
* ozp-react-commons
* ozp-iwc
* ozp-backend

In each of the front-end repos (all of them except ozp-backend), run: npm install

With the above setup complete, you're ready to make a release. For each of the repos:

1. make sure you have the latest: git checkout master; git pull
  * IWC automates the steps 2-8 below with `grunt releasePatch` `grunt releaseMinor` and `grunt releaseMajor`
1. bump the version number in package.json (application.properties for ozp-rest and _version.py for ozp-backend). typically just bump the patch number
1. generate the changelog. For center and hud: gulp changelog, for webtop: grunt changelog None of the other repos have changelogs
1. sanity check - ensure only package.json and CHANGELOG.md have changed: git status
1. make a commit for this release: git commit -am "release-X.Y.Z"
1. make the Jenkins tag: git tag -a release/X.Y.Z -m "vX.Y.Z"
1. make the semver compliant tag: git tag -a vX.Y.Z -m "vX.Y.Z"
1. push the commit and the tags to GitHub: git push --follow-tags


The Jenkins *-release jobs are configured to build the latest (newest) tag fitting the pattern 
release/*, but it doesn't always work right. Be sure to follow the steps above to double check that everything built correctly