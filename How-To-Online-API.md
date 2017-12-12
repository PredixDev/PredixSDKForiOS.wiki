The goal of this guide is to show you how to use the Online API provided by Predix SDK For iOS to make network requests to a Predix Cloud application or service.

## Prerequisites

* Completed the Getting Started Guide
* Completed the Authentication with native UI Guide

## **Getting a Bearer token from UAA**

Using the Authentication with native UI Guide as a base we are going to bring in the Authentication Manager and views from that project and wire up and authentication screen that takes us to a screen where we can simply press a button and send a request to a service in Predix without having to do anything with the UAA bearer token.

Given we are going to reference that example for authentication I you haven't visited the Authentication with native UI Guide I would suggest completing that guide first and then coming back.

### Updating the native authentication project

1. Open the project and navigate to the main storyboard.
2. Next add a new View Controller to the storyboard 

