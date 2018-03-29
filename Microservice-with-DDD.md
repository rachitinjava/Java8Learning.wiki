Microservice : A microservice is a self-contained unit that represents one module’s end to end functionality. 

DDD and Microservice :

1) Please structure your microservice along the bounded context.

2) DDD gives us a tool called Context Map which helps us in evaluating the existing applications towards more cloud native microservice architecture.

DDD Strategic Pattern:

What is bounded context? 

A Bounded Context is the logical boundary that surrounds a particular model. This keeps the knowledge inside the boundary consistent whilst ignoring the noise from the outside world.

1) Every sophisticated business domain consists of a bunch of Bounded Contexts.

2) Each Bounded Context contains models and maybe other sub-contexts.

The Bounded Context is also a boundary for the meaning of a given microservice.

With Example :

1) For Reservation, Event Management and Badges bounded conntext has its own model of customer.

2) This is the major enabler for independent Microservices.

3) Take a look at the name of the customer? maybe we want some shared data?


Context Map :

A Context Map is the global view of the application as a whole. Each Bounded Context fits within the Context Map to show how they should communicate amongst each other and how data should be shared.

1) Isolated view of bounded context does not deliver the overview of whole system.

2) By introducing a Context Map, we describe the context between models/contexts.

3) Starting point for the future transformation.


Context Map Patterns :

1) Shared Kernal : Two teams share a subset of the domain model including code and database. The shared kernel is often referred to as the core domain.

2) Customer / Supplier relationship : The downstream team is considered to be the customer, some thing customer is having the Veto rights.

3) Conformist : Downstream team conforms to the model of the upsream team. 
There is no translation of models and no vetoing. If upstream is a mess then it propogates to the downstream Model.

What could be the solution of the conformist?

4) Anticorruption Layer : This is a mapping layer or you could say a Mapping microservice. It is developed to protect the downstream microservice.

5) Separate ways : There is no connection between the bounded contexts of a system. This allows teams to find their own solution in their own domain.
	
	a) Asynchronous 
	b) Event or messages
	
6) Open / Host Service : Each Bounded Context offers a defined set of services that expose functionality for other systems. Any downstream system can then implement their own integration. This is espacially useful for integration requirements with many other systems.

Rest Controllers/Web Services

7) Published Language : Itis quite similar to the Open / Host Service. However it goes as far as to model a Domain as a common language between bounded contexts.




http://techprehension.com/2017/11/18/how-will-you-migrate-monolith-application-to-micro-services/