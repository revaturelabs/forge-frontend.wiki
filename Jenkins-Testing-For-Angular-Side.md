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
Failed on Jenknis side. 
