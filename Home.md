# MOD-Medicaid

<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a name="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">

  <h3 align="center">MOD-Medicaid</h3>

  <p align="center">
    Documentation for Health Connector's MOD-Medicaid middleware product.
    <br />
    <a href="https://github.com/HIRTA-HC/MOD-Medicaid"><strong>Explore the docs »</strong></a>
    <br />
    <!-- <br />
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">Product Overview</a>
      <ul>
        <li><a href="#focus-of-the-product">Focus of the Product</a></li>
        <li><a href="#dev-community">Dev Community</a></li>
        <li><a href="#stakeholders">Project Stakeholders</a></li>
      </ul>
    </li>
    <li>
      <a href="#product-design">Product Design</a>
      <ul>
        <li><a href="#data-access">Data Access</a></li>
        <li><a href="#data-management">Data Management</a></li>
        <li><a href="#data-storage">Data Storage</a></li>
        <li><a href="#user-interface">User Interface</a></li>
      </ul>
    </li>
    <li><a href="#tech-stack">Tech Stack</a></li>
    <li><a href="#deployment">Deployment</a></li>
      <ul>
        <li><a href="#hardware">Hardware</a></li>
        <li><a href="#cloud-infrastructure">Cloud Infrastructure</a></li>
        <li><a href="#software-environment">Software Environment</a></li>
      </ul>
    <!-- <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li> -->
    <li><a href="#reference-links">Reference Links</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>


<div align="left">
<!-- ABOUT THE PROJECT -->

## Product Overview

<!-- [![Medicaid][medicaid-diagram](https://example.com) -->


### Focus of the Product

The Heart of Iowa Regional Transit Agency (HIRTA) was awarded a Phase 2 agreement of the ITS4US Program for its proposed concept “Health Connector for the Most Vulnerable: An Inclusive Mobility Experience from Beginning to End” (Health Connector) by the United States Department of Transportation (USDOT). The goal of this project is to implement a scalable and replicable solution that enables inclusive access to non-emergency medical transportation for all underserved populations and their caregivers by resolving transportation access barriers with the use of advanced technologies

Health Connector is an innovative solution that will address various bottlenecks associated with transportation access to healthcare for HIRTA communities. Some of these challenges are key reasons behind missed appointments or the unacceptable level of preventive or as-needed healthcare in the HIRTA service area. 

The MOD-Medicaid Middleware is an open-source middleware product developed as part of Health Connector that allows data exchange between the HIRTA's transportation management system (MOD Platform TMS) and the State of Iowa Medicaid broker system. The Medicaid broker system uses Access2Care, which provides Non-Emergency Medical Transportation (NEMT) services to Medicaid and Medicare members, allowing Medicaid-funded trips to be provided through HIRTA's Health Connector for eligible Travelers. The middleware utilizes  bi-directional APIs provided by Via in the MOD Platform TMS and the Medicaid broker through Access2Care, who’s data is accessible via an API provided by Lyft. A translation engine is used at both API end points to translate data available from the APIs to a standardized data schema, enabling the data exchange by the middleware application. 

<!-- There are many great README templates available on GitHub; however, I didn't find one that really suited my needs so I created this enhanced one. I want to create a README template so amazing that it'll be the last one you ever need -- I think this is it.

Here's why:
* Your time should be focused on creating something amazing. A project that solves a problem and helps others
* You shouldn't be doing the same tasks over and over like creating a README from scratch
* You should implement DRY principles to the rest of your life :smile:

Of course, no one template will serve all projects since your needs may be different. So I'll be adding more in the near future. You may also suggest changes by forking this repo and creating a pull request or opening an issue. Thanks to all the people have contributed to expanding this template!

Use the `BLANK_README.md` to get started. -->

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Dev Community

The following vendors were involved in the development of this product:

* [Via](https://ridewithvia.com/): Provider of the transportation management software (TMS) used by HIRTA for booking and managing ride operations.
* [Access2Care](https://www.access2care.net/): Medicaid Broker for the state of Iowa
* [Lyft](https://www.lyft.com/): TMS for Medicaid rides requested through Access2Care


<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stakeholders

The intended audience for this middleware product includes, but is not limited to, transit operators, transit funders, healthcare providers, Medicaid, and healthcare transportation providers. While this application is specifically configured for HIRTA operations and the documentation is specific for HIRTA's deployment, it is intended to provide a general guideline for how the application could be modified for custom development or used as a basis for the development of a similar type of application for another agency or transit provider. The code and deployment instructions are specific to HIRTA's deployment with the selected vendors. Adaption of this application and/or custom development will require contractual agreements with the vendors specified above and coordination for provider-specific configurations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Product Design

The diagram below details the exchange of data between the TMS (provided by Via)
 and the Medicaid broker's trip API (provided by Lyft).
![Medicaid](https://github.com/HIRTA-HC/MOD-Medicaid/assets/171157016/b5a7de93-c1b5-497c-a64c-8438e2d9b9d0)

### Data Access

The middleware accesses rider and trip data through two APIs provided by Lyft (Medicaid side) and Via (TMS side). Steps to access these APIs and further documentation are described below.

#### Lyft

The [Lyft Trip API](https://www.lyft.com/developers/docs/tapi/api-ref/tapi-broker-main) provides access to ride requests made by Travelers through Access2Care (the Medicaid Broker). The process for gaining access to this API includes:

1. Use the [sign up](https://business.lyft.com/signup) link to create an account.
2. Create a client ID in the [Lyft Developer Portal](https://account.lyft.com/auth/email?next=https%3A%2F%2Fwww.lyft.com%2Fdevelopers%2Fapps&v=developer-portal) that will be approved by Lyft.
3. ATMS can [use client credentials OAuth flow](https://developer.lyft.com/docs/authentication#client-credentials-2-legged-flow-for-public-endpoints) to get an access token which can be used to communicate with Lyft APIs.

#### Via

The [ViaAPI](https://developer.ridewithvia.com/) is used to book and manage rides (the TMS) received via the middleware and originally from Lyft. The process for gaining access to this API includes:

1. Open a ticket with Via support for credentials for authentication for OAuth2, access to the Via Operations Center (VOC) and Via's Postman collection of the ViaAPI endpoints
2. Authenticate using OAuth2 with ViaAPI.
3. Provide secure URL for webhooks to receive status change updates and set up a listener port for the URL.
4. Get access to the VOC for testing API calls and status updates.

For the MOD-Medicaid middleware, connecting to either the MOD Platform TMS or the Medicaid provider requires sharing secret keys using OAuth2 standards


<!-- This is an example of how to list things you need to use the software and how to install them. -->
<!-- * npm
  ```sh
  npm install npm@latest -g
  ``` -->

### Data Management & Storage

The diagrams below show the data management and storage flows in non-AWS (Flask) and AWS based environments.

<img width="424" alt="flask-medicaid" src="https://github.com/HIRTA-HC/MOD-Medicaid/assets/171157016/80f5900b-db98-4bed-9e32-9b105053e506">

*Data management and storage flows using a non-AWS (Flask) environment*

<img width="500" alt="AWS-Medicaid" src="https://github.com/HIRTA-HC/MOD-Medicaid/assets/171157016/2c3ce4c3-6f94-49b5-8fab-f8ff3f80005d">

*Data management and storage flows in the AWS environment*

<!-- ### Data Storage -->

<!-- ### User Interface -->

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Tech Stack

Non-AWS Deployment:
* Execution Environment: Python 3.12 running Flask
* Database: Configurable for any relational database that is supported by SQLAlchemy (SQLite, MySQL, Microsoft SQL Server, Oracle) with no specific database dependencies. As built: SQLite
* Storage: Flask: Served from internal storage
* Authentication: Flask-Oauth2 library using OAuth2
* API Management: Flask
* Domain/DNS: N/A

AWS Deployment:

* Execution Environment: AWS Lambda running Python 3.12
* Database: AWS DynamoDB
* Storage: AWS S3 with AWS CloudFront CDN
* Authentication: AWS Cognito
* API Management: AWS API Gateway
* Domain/DNS: AWS Route 53



<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Deployment

This specific deployment of the Medicaid middleware product utilizes ViaAPI for the TMS endpoints and Lyft Trip API for the Medicaid Broker endpoints. The following deployment steps have been generalized to be applicable for use with any TMS and/or Medicaid Broker.

### Cloud Infrastructure

The following tables describes the cloud-based environment and libraries required to deploy the Medicaid middleware product as well as the non-cloud based environment and libraries.

<img width="398" alt="cloud-services" src="https://github.com/HIRTA-HC/MOD-Medicaid/assets/171157016/6543de02-e8cd-468e-a283-d1be5679b6ec">

### Software Environment & Cloud Infrastructure

The process for installing and deploying the MOD-Medicaid middleware in both non-AWS and AWS (cloud based) environments are described below.

#### Non-AWS installation

1. Generate public/private keys as described under [Data Access](href="#data-access").
2. Install required libraries:
   ```sh
   pip install Flask
   pip install Flask-OAuth
   pip install SQLAlchemy
   pip install Waitress
   ```
   * All of the sub dependencies for these libraries are also required. ‘Requirements_flask.txt’ provides an easy way for an installer to quickly install all required python libraries.
3. The entry point for the Flask application is in the root directory in the filename flask_app.py. Flask should not be directly invoked; rather a production WSGI Web Server should be utilized. Waitress is listed as an option for a production WSGI Web Server. To run the program in Waitress, issue the following command at the root of the codebase:
    ```sh
    waitress-serve flask_app:app
    ```
4. Ensure cybersecurity measures are taken:
* Proper authentication for the Medicaid broker via the TAPI API and OAuth2.
* Protecting the python application execution using a reverse proxy such as Apache, Nginx, or IIS.
* Protecting files against unauthorized writes from webserver users.
* Not executing the web server as root or with any elevated permissions.
5. Note: Python expects to read/write into one file: mod_db_v1.db. The middleware uses SQLite, which is performant for the purpose of this project and with a sizable participant size. Modifications could be made to the code to use an existing database. SQLAlchemy supports common databases such as:
* Microsoft SQL Server
* Oracle
* Postgres

#### AWS Installation

1. Using the included AWS Cloud Development Kit (CDK) framework, please refer to [AWS CDK](https://aws.amazon.com/cdk/) for the latest instructions. These middleware products were built using the AWS CDK v2. The following resources are required to proceed with installation:
* AWS Account
* AWS CDK CLI and authentication setup on the machine to execute to AWS CDK commands.
2. Refer to AWS documentation for the latest information on how to setup your computer to interact with your AWS account.
3. To build the AWS environment, navigate to your code directory and execute:
    ```sh
    cdk synth
    cdk deploy app
    ```
<p align="right">(<a href="#readme-top">back to top</a>)</p>





<!-- LICENSE -->
<!-- ## License

Distributed under the MIT License. See `LICENSE.txt` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
 --> 


<!-- CONTACT -->
## Reference Links

HIRTA ITS4US: [https://www.ridehirta.com/its4us](https://www.ridehirta.com/its4us)

Health Connector Site: [https://www.transithealthconnector.org](https://www.transithealthconnector.org)

USDOT ITS4US: [https://www.its.dot.gov/its4us/index.htm](https://www.its.dot.gov/its4us/index.htm)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[medicaid-diagram]: images/Medicaid.png
[Flask-medicaid]: images/Flask-medicaid.png
[aws-medicaid-diagram]: images/AWS-Medicaid
[cloud-services-diagram]: images/cloud-services.png
[python.org]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[python-url]: https://www.python.org/
[aws.amazon.com]: https://img.shields.io/badge/AWS-232F32?style=for-the-badge&logo=AmazonAWS&logoColor=white
[aws-url]: https://aws.amazon.com/
[aws.amazon.com/pm/dynamodb]: https://miro.medium.com/v2/resize:fit:655/1*bjd-Db1gbvIyxcJ8-D1AmA.png
[awsdynamo-url]: https://aws.amazon.com/pm/dynamodb/?gclid=Cj0KCQjw9vqyBhCKARIsAIIcLMFxxPZqEdK938GEeLSrt1DDbhlsak3TGhg7Ysf5AqGRH9Lnw6C5MX0aAmt5EALw_wcB&trk=390f2f77-1064-4521-bd83-27d9213b65c9&sc_channel=ps&ef_id=Cj0KCQjw9vqyBhCKARIsAIIcLMFxxPZqEdK938GEeLSrt1DDbhlsak3TGhg7Ysf5AqGRH9Lnw6C5MX0aAmt5EALw_wcB:G:s&s_kwcid=AL!4422!3!651751060005!p!!g!!dynamo%20storage!19852662209!145019198377

</div>

