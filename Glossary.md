**Click on the alphabet to jump to the relevant glossary words**

[A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [Q](#q) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z)

# A 
### Aggregate
Aggregate is a pattern in Domain-Driven Design. A DDD aggregate is a cluster of domain objects that can be treated as a single unit.

> <details close>
>  <summary>Additional Info</summary>
>  <p><br>
>  An example may be an order and its line-items, these will be separate objects, but it's useful to treat the order (together with its line items) as a single aggregate.
> 
>  An aggregate will have one of its component objects be the aggregate root. Any references from outside the aggregate should only go to the aggregate root. The root can thus ensure the integrity of the aggregate as a whole.
>
>  Aggregates are the basic element of transfer of data storage - you request to load or save whole aggregates. Transactions should not cross aggregate boundaries.
>  
>  **Related**  
>  [Domain Driven Design](#ddd---domain-driven-design)  
>  [Bounded Contexts]()  
>  
>  **Further Reference**  
>  [https://martinfowler.com/bliki/DDD_Aggregate.html]()  
>  
>  </p>
> </details>

# B
## Bounded Contexts
Bounded Context is a central pattern in Domain-Driven Design. It is the focus of DDD's strategic design section which is all about dealing with large models and teams. DDD deals with large models by dividing them into different Bounded Contexts and being explicit about their interrelationships.
> <details close>
>  <summary>Additional Info</summary>
>  <p>
>  
>  **Related**  
>  [Domain Driven Design](#ddd---domain-driven-design)  
>  
>  **Further Reference**  
>  [https://martinfowler.com/bliki/BoundedContext.html]()  
>  
>  </p>
>  </details>

# D
## DDD - Domain Driven Design
DDD is an approach to software development that centers the development on programming a domain model that has a rich understanding of the processes and rules of a domain. 
> <details close>
>  <summary>Additional Info</summary>
>  <p><br>
>  A particularly important part of DDD is the notion of Strategic Design - how to organize large domains into a network of Bounded Contexts.
>  
>  **Related**  
>  [Aggregates](#aggregate)  
>  [Bounded Contexts](#bounded-contexts)  
>  
>  **Further Reference**  
>  [https://martinfowler.com/bliki/DomainDrivenDesign.html]()  
>  
>  </p>
>  </details>

# E
## EDA - Event Driven Architecture
EDA is a software design pattern that allows systems to detect, process, manage, and react to real-time events as they happen. 
> <details close>
>  <summary>Additional Info</summary>
>  <p><br>
>  Event-driven architecture (EDA) describes a way of building your business applications so that business events trigger actions within the systems. 
>  For instance, an event could be the change of a shipping address in one system which is then automatically cascaded to all interested services.
>  
>  **Related**  
>  [Event Store]()  
>  [Publisher]()  
>  [Subscriber]()  
>  
>  **Further Reference**  
>  [https://www.confluent.io/learn/event-driven-architecture/]()  
>  [https://www.thoughtworks.com/en-au/insights/decoder/e/event-driven-architecture]()
>  [https://aws.amazon.com/event-driven-architecture/]()
>  
>  </p>
>  </details>

## Event Sourcing
Event sourcing persists the state of a business entity such an Order or a Customer as a sequence of state-changing events.
> <details close>
>  <summary>Additional Info</summary>
>  <p>
>  
>  **Related**  
>  [Event Store]()  
>  
>  **Further Reference**  
>  [https://microservices.io/patterns/data/event-sourcing.html]()  
>  
>  </p>
>  </details>

