Idempotency mechanism for requests:
1. Clients send requestId
2. Controllers create an IdentifiedCommand<Command, string>(new BusinsessLogicCommand, requestId).
3. IdentifiedCommandHandler gets triggered and checks if the command exists using a request manager based on the Id.
   3.1. If it exists it It invokes abstract CreateResultForDuplicateREquest() which returns true in the business command handler implementations (all buisness commands return boolean)
   3.2. If it doesn't it invokes requestMAnager.CreateRequestForCommand(which saves a record in the database table called requests, after it checks again if the request exists and throws exception if it fails the second check) then invokes the corresponding mediator with the buisness command.
