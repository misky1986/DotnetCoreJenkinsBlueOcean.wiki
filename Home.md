Welcome to the DotnetCoreJenkinsBlueOcean wiki!

Create a CI & DI pipe for dotnet core projects using the following frameworks and tools:

* dotnet core 2.0 or above
* Jenkins - Install needed plugin for JFrog artifactory and build chain pipeline
** Build project
** Unit test, analyze code, run licens check
** Run integration test
** Package code locally i JFrog Artifactory
** Run accept test
** Run performance test
** If all tests and analyze steps is successful and on master branch, install app on server
* JFrog artifactory for storing local nuget packages on prem
* Sonarqube for analyzing test

The above should be should up with docker using docker-compose.

This is only a test of the concept
