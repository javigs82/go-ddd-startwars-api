# go-ddd-startwars-api

Go Rest API sample designed by **Domain Driven Design** &amp; Onion architecture (with ports and adapters).

This service aims to develop restful endpoints about start wars entities provided by `swapi.info` while applying principles of Domain Driven Design.

In this project you'll see the following in action:
 - Domain Driven Design: Onion Architecture with Ports and Adapters
 - Go API on top of `gin-gonic` framework

## Requirements

**Main** requirements of this projects are:
 - Develop user stories
 - DDD framework to design the software
 - SOLID principles is a must
 - Data will never be stored, so avoid usage of persistence mechanisms is a must

### User Stories
#### 1. Searching people and startships

**AS A** Star Wars fan  
**I WANT** to see the information about PEOPLE and STARSHIPS being able to sort the information and search by too  
**SO THAT I** can have fun searching about Star Wars information.


##### Acceptance Criteria

 - Web application to display information from SWAPI (https://swapi.info/).
 - The Web application should read and display information in a web browser, from the API endpoints:
     - people
     - starships
 - The Web application should allow to **sort the data by "name" and "created" fields, in descending and ascending order
  both cases**.
 - The mechanism for sorting should be designed following the "Open-closed" principle.
 - Visualize the data using `json` format.

#### Definition of Done

After run the server, please click on the following links to check if result is what expected 

 - Sort by name asc: http://localhost:8080/people?sort=%2Bname
 - Sort by name desc: http://localhost:8080/people?sort=-name
 - Sort by created asc: http://localhost:8080/people?sort=-created
 - Sort by created desc: http://localhost:8080/people?sort=%2Bcreated

## Domain Driven Design

This web service is designed under DDD paradigm. Domain-driven design is not a technology or a methodology. 
DDD provides a structure of practices and terminology for making design decisions that focus and accelerate software 
projects dealing with complicated domains.


### Layers in DDD

The layers are a logical artifact, and are not related to the deployment of the service. 
They exist to help developers manage the complexity in the code.

You want to design the system so that each layer communicates only with certain other layers.

Please take a look into following image to have a global vision of how the framework addresses layer design
![DDD layered arch](http://www.joaopauloseixas.com/howtodoit.net/wp-content/uploads/2011/04/Domain-Driven-Design-Overview-of-a-Layered-Architecture.png)

#### Domain Model Layer

Responsible for representing concepts of the business, information about the business situation, 
and business rules. State that reflects the business situation is controlled and used here, even though the technical 
details of storing it are delegated to the infrastructure. This layer is the heart of business software.

#### Application Layer 

Defines the jobs the software is supposed to do and directs the expressive domain objects to work out problems. 
The tasks this layer is responsible for are meaningful to the business or necessary for interaction with the application
layers of other systems. This layer is kept thin. It does not contain business rules or knowledge, but only coordinates
tasks and delegates work to collaborations of domain objects in the next layer down. It does not have state reflecting
the business situation, but it can have state that reflects the progress of a task for the user or the program.

#### Infrastructure Layer 

That is how the data that is initially held in domain entities (in memory) is persisted in databases or another 
persistent store.

In accordance with Persistence and Infrastructure Ignorance principles, the infrastructure layer must not “contaminate” 
the domain model layer. You must keep the domain model entity classes agnostic from the infrastructure that you use to 
persist data (EF or any other framework) by not taking hard dependencies on frameworks.

### Nouns

Nouns found while domain analysis are:
 - People
 - Startship

which they reflect the model of the services

### Verbs

Verbs are in charge of the definition of the functionalities represented as endpoints

 - /people: endpoint to get all people. It defines one mandatory param `sort` that can take the following values: 
 {`+name`,`-name`,`+created`,`-created`}
    
 
## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing 
purposes. See deployment for notes on how to deploy the project on a live system.


To get the code:
-------------------

Clone the repository:

    $ git clone https://github.com/javigs82/go-ddd-startwars-api.git

If this is your first time using Github, review http://help.github.com to learn the basics.

## Prerequisites

What things you need to install the software and how to install them
* Go
* Docker

## References and Sources

- [Design a DDD-oriented microservices](https://docs.microsoft.com/en-us/dotnet/standard/microservices-architecture/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)
- [Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)
- [DDD](https://pehapkari.cz/blog/2018/03/28/domain-driven-design-services-factories/)

## Author

* javigs82 [github](https://github.com/javigs82/)

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE) file for details
