Idempotency mechanism for requests:

1. Clients send requestId
2. Controllers create an IdentifiedCommand<Command, string>(new BusinsessLogicCommand, requestId).
3. IdentifiedCommandHandler gets triggered and checks if the command exists using a request manager based on the Id.
    1.  If it exists it It invokes abstract CreateResultForDuplicateREquest() which returns true in the business command handler implementations (all buisness commands return boolean)
    2.  If it doesn't it invokes requestMAnager.CreateRequestForCommand(which saves a record in the database table called requests, after it checks again if the request exists and throws exception if it fails the second check) then invokes the corresponding mediator with the buisness command.


On domain events dispatching:
1. If using same classes (Entities) for domain entities and ef core entities you can get the entities with any events using the dbContext.ChangeTracker, but in my case there should be a entityTracker(scoped lifetime to make sure it is used per request only, maybe injected into use case classes (command handlers) ) that tracks which entities in the request should be checked for domain events and from it mediator.Publish can  be used for dipsatching events (Inotification0 before commiting to the persistence .
    1. This will ensure that we dont tie our domain entities with EF and other ORMs can be used freely.
    1. If we want to use EF for database schemas, migrations etc. We can have **internal** entities in the infra layer and not use them anywhere else. We can also use them along with mORMs like Dapper who can handle reading and writing so that we don't have to use scripts for database creation, alteration, seeding etc. 
2. Use MediatR's pipeline behavior to wrap requests that require transactional persistence.
    1. One option is to have the save changes in the pipeline behavior class and skip the UnitOfWork save changes which will result in no checkpoints between different entity writes/updates (repository method should deffinetly not have save changes internally).
    1. Have the SaveChanges call from the Unit of work from handler so that you have checkpoints if you have multiple savechanges calls in one request, although following one the **one aggregate one transaction** rule by Eric evans this case should be avoided, so you will probably end up with a single SaveChanges call per handler invocation anyway.
    1. In the pipeline behavior use a anonymous lambda to wrap the transaction in context.Datbase.ExecutionStrategy(await => {});

**Atomic multi aggregate transactions** vs **Eventual consistency** -> Investigate mechanisms for handling async fails like power or service outages.