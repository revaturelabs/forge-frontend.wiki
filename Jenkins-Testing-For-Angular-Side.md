# Jenkins Testing For Angular Side
## Summary 
### Current Status: 
Work Around
### Basic Set Up
1. Install Jenkins to AWS
2. Add plugin to Jenkins to run npm and ng commands
3. Upload Project to GitHub
4. Run angular tests on Project
### Problem:
Could not run Angular's Karma & Jasmine tests through AWS on Jenkins. 
### Work Around: 
DevOps members have installed Jenkins on their own computers and are able to run tests there.

## Fix Attempts
### #1 Headless Browser, --watch=false
#### Overview
A headless brower will run the logic of a browser, but will not have the window pop up.
By adding --watch=false it eliminates the UI interaction requirments that obstruct automation.
#### Implementation Details
Inside of forge-frontend/Forge
    ng test --watch=false --browsers=ChromeHeadless
#### Failure Reason(s)
Failed on Jenknis. No Chrome on AWS

### #2 Install Chrome / Firefox to AWS
#### Overview
If there is no browser on the AWS, then install one
#### Failure Reason(s)
Because AWS is a custom Linex implementation, this becomes a far more complex task to pull off. In investigating what needs to be done exactly the lead for solution #3 came up.

### #3 Install Puppeteer and run Chromium through it.
#### Overview
"Puppeteer is a Node library ... (that) can also be configured to use full (non-headless) Chrome or Chromium."
-https://developers.google.com/web/tools/puppeteer/
Because Puppeteer comes with Chromium, it made sense to try installing them as a set and then calling Chromium through Puppeteer
#### Failure Reason(s)
Puppeteer could not run properly due to missing dependencies on the AWS side. Like problem #1 there were issues with missing files/dependencies.
