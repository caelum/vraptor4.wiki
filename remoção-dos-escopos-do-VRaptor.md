Nós removemos todos os antigos scopos do core do vraptor. <br>
No lugar deles, você pode usar os seguintes escopos definidos no pacote `javax.enterprise.context`:

```Java
@javax.enterprise.context.RequestScoped
@javax.enterprise.context.SessionScoped
@javax.enterprise.context.ApplicationScoped
@javax.enterprise.context.ConversationScoped
@javax.enterprise.context.Dependent
```