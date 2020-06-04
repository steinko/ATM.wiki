Software Architecture ATM


## Purpose of the document

This documnet decribes the software architectur, how the architecure fullfill the requirments and how the system architecture impacts the development and operation od the ATM ITsystem

## Goal of Software Arcitecture
To minimize the human resources required to develop and operate the required IT system.

## Introduction

Software Architecture represents the significant desing descision that shape a IT system where significant in is measured in cost of change. 
The measure to structural quality is the measure of effort required to meet the needs of the stakeholders. If the effort is low and stays low throughout the lifetime of the system, the design is good. If that effort grows with each new release, the design is bad.
 

Architecture of a software product is shaped by those that developed and operate it. The form of that shape is the division of that system into components, the arrangment of those component, and the way inn those component communicate communicate with each other.

The purpose of the shape is to facilitate the development,  deployment, operation, and maintaince of the software system contain within it.

The strategy behind the facilitation is to leave as many options open as possible, for as long as possible.

The primary purpose of architecture is to support the lifecycle of the system. Good architecure make the system easy to understand, easy to develope, easy to maintain and easy to deploy. The ultimate goal is to minimise the liftime cost of the system and maximise the development and operation productivity.

The ATM system will be an enterprise software system. Enterprise software system are about the display, manipulation, and storage of large amounts of often complex data and the support or automation of business processes with that data.

Enterprise software should satisfy the needs of an organization.

Some of the problems that can occure when one develope and operate  of a enterprise software system are
	•	The complexity and fragmentation of IT landscapes
	•	Ever-changing business processes and requirements
	•	The need to learn and integrate new technologies, such as big data, cloud, etc.
	•	Lack of engament from stakeholders
	•	Difficult to change the legacy IT systems. The cost of implementing changed requirements can  get higher than the buisnesss value.
	•	Much of the software development resources is used to replace legacy systems

To solve theese problems do we need to 

Increase Efficiency

Decrease Time To Market
The system must be maintainablility, te

Increase Productivity
	•	Easye to to changes mainttainablity, 
	•	Testablity
                Deployability

Increase Visisbility 
	•	Quality
	•	Report from the automatic test exeution
	•	Code quality repotrting
	•	Progress
	•	Repoort on  definition done 

Increase Agility





In order to know what to develope must the need be expressed in needs in requirments.


Want to develope the system in java.

Alternative framworks
JEE


The quality attributes is affected by the software development prosess, desing, implementaion , and deployment.

Development of the Architecture
Started with the domain model as pojo, the cucumber scenario as automatic spesification and system test,  junit as unit and integration test. All the code was defined in one project

Added win in the same project

Wanted to store the data persistent. Seleted use of the spring jpa to avoid a lot of boiler plate programing(productivity, reliability, maintainability, portability)-



Wanted to web as gui (Split into multimodel project, selected wicket as the web framwork ( Testability, Reliability,Maintainability)


Neded Mocks to test the service layer unit test. Selected mockito because it was integrated in spring . 


Non functional requirment

Deplployaility
  Compoent cohesion principles
     The Reuse/Relase Equivivalence Principle (Group for reuse)
        The grannule of reuse is the grannule of relase.
       
     The common closure principle (Group for maintance)
        Gather into the component those classes that change for the same reasons and at the same times. Separate into different components those classes that change at different times and  for different reasons.
     The common reuse principle (Split to avoid uneeded relases)
       Do not force users of a component to depend on things they don't need.

Focus on REP and CRP . To many components are impacted when simple changes are made.
Focus on CCP and REP To many uneeded relases to be generated.

Portability

Testability

Improved testability
of dependent classes 

CustomerService class holds reference to the CustomerRepository interface. FixedDepositJdbcDao and FixedDepositHibernateDao are concrete
implementation classes of CustomerRepository interface.  Unit testing of CustmerService class, you can substitute a mock implementation of CustmerRepository interface.  The  unit test doesn’t require a database. If the CustmerService class had direct reference to FixedDepositJdbcDao or FixedDepositHibernateDao
class, testing FixedDepositService class would have required setting up a database for testing purposes. This shows that by using a mock implementation of dependency interface, you can save the effort
to setup the infrastructure for unit testing your dependent classes. 

Maintainability
	•	Analysebility
	•	Testability

Reliability
	•	Maturity
	•	Freqent Automatic Regression testing( Bug repellent)

Efficiency

Time To Market
The system must be maintainablility, te

Productivity
	•	Easye to to changes mainttainablity, 
Visisbility 
	•	Quality
	•	Report from the automatic test exeution
	•	Code quality repotrting
	•	Progress
	•	Repoort on  definition done 

Agility
	•	Maintainaable,
Testability
	•	Test




Principels:
	•	Don’t distribute before it is nessesary
	•	Take arcitecural decition as late as posibble
	•	Try desing the system so that few architctual decition is needed (flexible system)
	•	Use java as much as possible
	•	Use open software as much as possible
	•	Replace problem parts 
	•	Support cross functional team that completes features on by one
	•	Use product that have a large community and amongst the most used.
	•	Possibility  to delivery often
	•	Keep the testcode out of production code
	•	As much as possible of configuration in code instead of file or annotation
	•	Keep mocking at a mininmum
	•	Write test first 
	•	Test are eksampels
	•	State verification
	•	Fixturedesing by a test to test  basis
	•	Test one at the time
	•	Test is basis for the next layer
	•	Declare with import all dependencies of the class
	•	Itrative and incrementail quantification of the quality attributes
	•	SOLID
                   The Singel Responsiblility Principle
                   Open-Close Principle
                   The Liskov Substitution Principles
                   The Interface Substitution Principles
                   The interface Segregation Principles
                   The Dependicy Inversion Principles






With the model can a bank manage bank accounts for customer, and customers can  interact with the ATM. The ATM class handle the states for interacting with customer for withdraw of money. The GUI and the system tests communicate with ATM class.
The BankAccount and Customer are Entities (Evans, 2004) identified Bank Account by id and  Customer by customer number. This system is created for one bank so class Bank will be a Singleton (Gamma, 1995). 


Software Arcitecture

Goal: To minimize the human resources required to develop and operate the required IT system.

The measure to design quality (structure quality) is the measure of effort required to meet the needs of the stakeholders. If the effort is low and stays low throughout the lifetime of the system, the design is good. If that effort grows with each new release, the design is bad 

Use of frameworks the are use by many  and have a county the developer

Support achievement of  devops goals

Maiintinablire
  Tolerate change
  Easy to undertsad
  Basis for compnents that can be used in many sofware system
Leranability
Testability
Performance
Security

Ease of automation.

Evelutionalt architectire

12 Factore Arcitecture
Solid Principles

All code, configuration and documentation should be stored in a version controll system

Layered Architecture
  Presentation Layer  
       (React /Javascript)
       
       
Controll (REST)
Service
Domain
Repository

Compinents
    ATM presentaion Laure
    ATM Microservice
    Bank Microservice



MicroService
    ATM
    Bank


Vise kall struktur
Domain Model
Deployment Model 
