We have removed old vraptor scopes. Instead you can use the <br>
following scopes defined on `javax.enterprise.context` package:
```Java
@javax.enterprise.context.RequestScoped
@javax.enterprise.context.SessionScoped
@javax.enterprise.context.ApplicationScoped
@javax.enterprise.context.ConversationScoped
@javax.enterprise.context.Dependent
```