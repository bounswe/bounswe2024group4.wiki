## What is API (Application Programming Interface)
An API, or application programming interface, is a set of rules or protocols that let software applications communicate with each other to exchange data, features and functionality.APIs simplify application development by allowing developers to integrate data, services and capabilities from other applications, instead of developing them from scratch. APIs also give application owners a simple, secure way to make their application data and functionality available to internal departments within their organizations. Application owners can also share or market that data and functionality to business partners or third parties.
## How an API works
A simple way to understand how APIs work is to look at a common example—third-party payment processing. When a user purchases a product on an ecommerce site, they may be prompted to “Pay with Paypal” or another type of third-party system. This function relies on APIs to make the connection.

* When the buyer clicks the payment button, an API calls to retrieve information—also known as a request. This request is processed from an application to the web server through the API’s Uniform Resource Identifier (URI) and includes a request verb, headers, and sometimes, a request body.
 

* After receiving a valid request from the product webpage, the API makes a call to the external program or web server, in this case, the third-party payment system.
 

* The server sends a response to the API with the requested information.
 

* The API transfers the data to the initial requesting application, here the product website.

While the data transfer will differ depending on the web service being used, the requests and responses all happen through an API. There is no visibility on the user interface, meaning APIs exchange data within the computer or application, and appear to the user as a seamless connection.

## Common examples for API use
* **Universal logins:** A popular API example is the function that enables people to log in to websites by using their Facebook, Twitter or Google profile login details. This convenient feature allows any website to leverage an API from one of the more popular services for quick authentication. This capability helps save them the time and hassle of setting up a new profile for every web application or new membership.
* **Travel booking comparisons:** Travel booking sites aggregate thousands of flights, showcasing the cheapest options for every date and destination. APIs enable this service by providing application users access to the latest information about availability from hotels and airlines.
* **Internet of Things (IoT):** These “smart devices” offer added functionality, such as internet-enabled touchscreens and data collection, through APIs. For example, a smart fridge can connect to recipe applications or take and send notes to mobile phones through text message.
## Steps to develop an API
1. Define Clear API Objectives and Goals
2. Use Meaningful and Consistent Naming Conventions
3. Version Your APIs to Maintain Backward Compatibility
4. Implement Proper Authentication and Authorization Mechanisms
5. Document Your APIs Comprehensively
6. Provide Descriptive Error Messages and Status Codes
7. Validate Input Data and Handle Validation Errors
8. Optimize API Endpoints for Performance and Scalability
9. Implement Rate Limiting and Throttling to Prevent Abuse
10. Use Appropriate HTTP Methods (GET, POST, PUT, DELETE) for CRUD Operations
## Sources
* [astera](https://www.astera.com/type/blog/api-development/)
* [ibm](https://www.ibm.com/topics/api)