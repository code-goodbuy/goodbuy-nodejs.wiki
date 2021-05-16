# Welcome to Goodbuy Wiki!
## Goodbuy Backend Repository


## Introduction
 
This is the repository of Goodbuy Project CODE University SS 2021. Detailed information can be found [here](https://app.code.berlin/projects/ckjaeqzpr00720vmeeznknkuh). 


## Motivation 

Consume for a better world! Project Goodbuy is about providing guidance to customers who need information for sustainable consumption patterns as a web application. 

There are many products that are behind several suspicious corporations that are not easy to notice that the product is from these companies. There are also so many subsidiaries of these companies that it is not easy to notice where it’s from.  

Our goal was to provide the information more closely. We come up with a user story that users can scan the product while purchasing and our product can give you the information back about the exact product info based on barcode i.e. EAN number. 

## Product Basic Usage
Our product enables the user to do the following:

1. Scan the EAN of the product
2. Send the request with EAN 
3. Check the database if the product exists already
4. If yes, send back the information of the product
5. If no, save the product and trigger the scraper for later search result

## What is it?

The backend infrastructure of this project mainly consists of four microservices - REST API, RabbitMQ scraper, monitoring server, and MongoDB database. We also have an image recognition service server, though it will be connected later on.

## Build Status

[![Build Status](https://travis-ci.com/code-goodbuy/goodbuy-nodejs.svg?branch=dev)](https://travis-ci.com/code-goodbuy/goodbuy-nodejs)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/code-goodbuy/goodbuy-nodejs)
![Issues](https://img.shields.io/github/issues/code-goodbuy/goodbuy-nodejs.svg)
![Issues](https://img.shields.io/github/issues-closed/code-goodbuy/goodbuy-nodejs.svg)
![Issues](https://img.shields.io/github/issues-pr/code-goodbuy/goodbuy-nodejs.svg)
![Issues](https://img.shields.io/github/issues-pr-closed/code-goodbuy/goodbuy-nodejs.svg)

## Built with

![ts](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![nodejs](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![mongodb](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![aws](https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

..and RabbitMQ, Docker too! (can't find the badge :D)

## Setup

Prerequisite: 
- Env variables - [Passcamp](https://www.passcamp.com/) or contact one of our contributor via email or discord channel!
- Node.js 14.16.1^ 
- MongoDB community 4.4.1^

### Installation

You can run the REST API server locally.
1. Clone the source code 
```
git clone https://github.com/code-goodbuy/goodbuy-nodejs && cd goodbuy-nodejs
```

2. Checkout the dev branch
```
git checkout dev
```

3. Add global ENV variables (list shared via PassCamp) - mandatory
4. Install Node.js (will also install NPM)
5. Install MongoDB as a local database and run the service daemon

- [Ubuntu](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)
```
sudo service mongodb start
```
- macOS
```
brew services start mongodb-community@4.4
```

6. Install project dependencies
```
npm i
```

7. To compile Typescript, move to /src folder
```
npx tsc -w -p .
``` 

8. Run the server locally
```
npm run local
```




## Overview of the Structure

![Overview of the structure](https://i.imgur.com/9UyAgcm.png)

### NGINX Load Balancer

- It is currently connected to the REST API server and scraper but it can be connected to more API servers later if necessary. It is supposed to handle all the requests from the client and distribute the load into multiple servers when heavy traffic happens. For the current iteration, we don’t necessarily need the load balancer but we placed it for scalability in mind. 

### REST API Server

- As the diagram above shows, it is the center of the backend system. It only serves as an API server. It receives the REST API request from the client and responds with data from MongoDB accordingly.  Potentially every API call would be saved in /log, transferred to a centralized monitoring server for analysis of the traffic. 


- Detailed API documentation can be found [here](https://app.swaggerhub.com/apis-docs/Goodbuy-node/Goodbuy/1.0.0#/) in swaggerhub.


### RabbitMQ Message Broker

- RabbitMQ scraper server is for patching the data from OpenFoodFacts database to the matched product collection in MongoDB. It only gets triggered when a user requests a non-exist product in our database. 

### Prometheus/Grafana Monitoring Server

- The name is self-explanatory - it gathers hardware metrics of every AWS instance from the node-exporter agent and API calls into one place for observability purposes. You can set the notification setup on certain metrics to be alerted in a timely manner. 

### MongoDB Atlas

- Currently, we use our database on MongoDB Atlas as a platform. It serves mainly two instances - team Goodbuy database and OpenFoodFacts database that we cloned from [here](https://world.openfoodfacts.org/). 

## Tests

To run the tests:
```
$ npm run test
```

## Security Measures

### OWASP Threat Dragon Model
![Threat Model Overview](https://i.imgur.com/2LKnrl5.png)

This is a list of the cybersecurity measures we have implemented in our project.
It implements the major threats we have assessed through our threat modeling.

- Password hashed in the database
- Email verification
- Input type validation
- Input size validation
- JWT authentication token
- JWT refresh token
- VPN for ssh access to our VPC / EC2 instances
- Inbound restrictions on every EC2 instance for every service running
- NGINX reverse proxy
- HTTPS (TLS)
- Changed default passwords
- Restricted users for MongoDB & RabbitMQ
- Secured secrets and credentials in environment variables
- Configured headers:
  - Content-Security-Policy "default-src 'none'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'; style-src-elem gb-be.de;"
  - Strict-Transport-Policy "max-age=31536000; includeSubDomains" always;
  - X-Frame-Options: DENY
  - X-Content-Type-Options nosniff
  - X-XSS-Protection “1; mode=block”

That last point gives us an A+ grade in the Mozilla Observatory ([link](https://observatory.mozilla.org/analyze/gb-be.de)).


## MongoDB NoSQL Database Model

### ![MongoDB NoSQL Database Model](https://cdn.discordapp.com/attachments/803208107173216287/839837149058826301/unknown.png)

#### Notes
- The database is centralized around product collection
- Ean(barcode number) is an absolute unique number, it is assigned as product Id and index
- Brand/Corporation is embedded inside of product collection
- One user can have many products: it can be changed in the upcoming iteration
- Product collection have scraper_info field for enumerating unscraped product feature
- Product ID and state has a compound index for optimizing query speed
- email field of user collection is indexed for optimizing query speed

#### Backup & Rollback Strategy
![MongoDB Atlas Backup Status](https://i.imgur.com/pReaEvK.png)
- Openfootfacts cluster snapshot is saved into AWS S3 bucket every 6 hours, the data can be restored via MongoDB Atlas console if necessary.


### What did we do:

#### Darjusch
   Setting up the backend architecture with Anthony.

   RestAPI: 
    JWT authentication and authorisation.
    Everything related to Product, Authentication + Authorisation routes including validators, controllers, tests, middleware.
    Error handler. 
 
   
  Documenting the api: ( for my routes )
    https://app.swaggerhub.com/apis/Goodbuy-node/Goodbuy/1.0.0#free

  Architectural design of api: ( a bit outdated )
    https://cacoo.com/diagrams/rnbFT6a4SGyJymzM/4FB51

  Monitoring: 
   Grafana + Prometheus

  Logging:  ( With Jongwoo ) 
    Grafana + Loki + Promtrail  
 
  Reverse Proxy: ( With Anthony ) 
    Nginx

## Credits

@5h3rr1ll - Anthony Sherrill  
@Darjusch - Darjusch Schrand  
@jwdotpark - Jongwoo Park  
@d-pettersson - David Pettersson

## Licence

[![GitHub license](https://img.shields.io/github/license/Naereen/StrapDown.js.svg)](https://github.com/Naereen/StrapDown.js/blob/master/LICENSE)




