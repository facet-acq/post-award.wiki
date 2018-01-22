In an environment dominated by monoliths, agility is key to the success of this and any FACET-Acq project. This is the single guiding principle.

## Goals/Initial Decisions

### User Interface/User Expereince

- **UI/UX** [VueJS](https://vuejs.org/) Framework
- Single page application design
- **Styling** [Bulma](https://bulma.io/) CSS framework
- **Dynamic Updates** [Socket.io](https://socket.io/) web sockets to avoid polling
- **Authentication** with [X.509 certificates](https://pkijs.org/)
- **Authorization** with [JWT](https://github.com/tymondesigns/jwt-auth) for statesless management of authorization and user recognition

### Application Logic

- [Laravel](https://laravel.com/) MVC framework for the application layer/backend
- [Php](http://php.net/) 7.1+ Server Side Scripting
- [Php-FPM](https://php-fpm.org/) Interpreter
  - This can be deployed within a UNIX socket interface to comply with all security requirements for network interfaces
- [NGINX](https://www.nginx.com/) Web Server 
  - This can be swapped with Apache2 if deployment standards have not yet been developed for this modern and extremely high-performance web server

### Database/Persistence

- [PostgreSQL](https://www.postgresql.org/) 9.6.x+
- [Redis](https://redis.io/documentation) 4.0.5+
- [S3](https://aws.amazon.com/s3/) persistent file storage with 11-nines durability

### Continuous Integration

- [Travis-CI](https://travis-ci.org/)
- Automated test coverage
  - [Laravel Dusk](https://laravel.com/docs/5.5/dusk)
  - [PHPUnit](https://laravel.com/docs/5.5/http-tests)
  - [Vue Unit Testing](https://vuejs.org/v2/guide/unit-testing.html)

## Deployment

### Infrastructure as Code

Given that many agencies struggle with cloud procedures and adoption, as well as the anticipated need for realistic deployment for testing and security review; the project maintains an 'infrastructure' directory with [Terraform](https://www.terraform.io/) infrastructure as code. This provides out of the box idempotent infrastructure deployment geared toward the [AWS](https://aws.amazon.com/) platform. 

## Infrastructure Provider

While this project is not directly endorsing AWS, it is the dominant cloud services provider and includes a [FedRAMP](https://www.fedramp.gov/) certified infrastructure set as well as [ISO-27001](https://www.iso.org/isoiec-27001-information-security.html) & [ISO-9001:2015](https://www.iso.org/obp/ui/#iso:std:iso:9001:ed-5:v1:en) certification.

While the application stack can be deployed on bare metal, on-premise virtualization, or in an air-gapped network, the cost and security benefits of AWS make it a compelling option and convenient testing paradigm.

## Containerization

The security advantages of a well-architected [Docker](https://www.docker.com/) container deployment of application components make this a worthwhile option to explore. Additionally, in a cloud-based environment, such containers allow for faster scaling during high volume transaction processing and pay for this increased capacity only when necessary.

To maximize scalability and resiliency, application containers are designed to be stateless and independent. The application is designed to sustain 99.99% availability and maintain data integrity with 99.999999999% durability including the simultaneous loss of two data centers within a single region without processing or user impact.

![Architecture diagram of Post-Award system deployment](https://raw.githubusercontent.com/facet-acq/post-award/develop/design/DeployingPostAward.png)

### EDI Processing

While data will be processed by Post Award itself as RESTful API calls, most data today is handled as some form of EDI including X12 and XML data. To provide parity, the application supports this structure and has been designed for 99.99% availability across two geographic regions and two isolated/distinct data centers within each region.

![Architecture Diagram for EDI Processing and Archival](https://raw.githubusercontent.com/facet-acq/post-award/develop/design/IncomingData_Handling.png)