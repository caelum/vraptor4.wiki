Descrever aqui um gua das mudanças entre o vraptor 3 e vraptor 4, como migrar, etc.

###Containers IoC

A maior alteração do VRaptor é de usar o CDI (Context Dependency Injection). Com isso não é necessário mais usar os providers anteriores (Guice, Pico e Spring).

###Validação

A validação fluente foi removida, e agora você pode usar o Bean Validation. Para compatibilidade você pode usar os métodos `Validator.check(boolean, Message)` para efetuar validações mais simples.

###Remoção dos escopos

Nós removemos todos os antigos scopos do core do vraptor. No lugar deles, você pode usar os seguintes escopos definidos no pacote `javax.enterprise.context`:

```Java
@javax.enterprise.context.RequestScoped
@javax.enterprise.context.SessionScoped
@javax.enterprise.context.ApplicationScoped
@javax.enterprise.context.ConversationScoped
@javax.enterprise.context.Dependent
```

###Não existe mais a interface Localization

No lugar de receber a `Localization` e chamar os métodos `.getLocale()` ou <br>
`.getBundle()`, agora você pode injetar diretamente esses elementos, algo como:
```Java
public class MinhaClasse {

	@Inject private Locale locale;
	@Inject private ResourceBundle bundle;
}
```

A maior diferença é que onde você fazia: 

``` Java
localization.getBundle().getMessage("key");
```
 
Você vai chamar diretamente o `getString` do bundle:

```Java
bundle.getString("key");
```

### Novo modelo de interceptor sem Interface

Ver no capítulo de interceptores.