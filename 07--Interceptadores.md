O uso de interceptadores é feito para executar alguma tarefa antes e/ou depois de uma lógica de negócios, sendo os usos mais comuns a validação de dados, controle de conexão e transação do banco, log e criptografia/compactação de dados.

###Como interceptar?

No VRaptor utilizamos uma abordagem onde o interceptador define quem será interceptado, muito mais próxima a abordagens de interceptação que aparecem em sistemas baseados em <strong>AOP</strong> (Programação Orientada a Aspectos).

Portanto, para interceptar uma requisição, basta anotar a classe com a anotação `@Intercepts`. Assim como qualquer outro componente, com o uso das anotações de escopo você pode dizer em que escopo o interceptador será armazenado.

###Exemplo simples

A classe a seguir mostra um exemplo de como interceptar todas as requisições em um escopo de requisição e simplesmente mostrar na saída do console o que está sendo invocado. Lembre-se de que o interceptador é um componente como qualquer outro e pode receber quaisquer dependências por meio de Injeção de Dependências.

```java
@Intercepts
@RequestScoped
public class Log {

    @Inject
    private final HttpServletRequest request;

    @AroundCall
    public void intercept(SimpleInterceptorStack stack) {
        System.out.println("Interceptando " + request.getRequestURI());
        // código a ser executado antes da lógica

        stack.next(); // continua a execução
    }
}
```

Para executar um código apenas antes ou depois da execução do controller, podemos usar as anotações `@BeforeCall` e `@AfterCall`:

```java
@Intercepts
@RequestScoped
public class Log {
    @BeforeCall
    public void before() {
        // código a ser executado antes da lógica
    }
    @AfterCall
    public void after() {
        // código a ser executado depois da lógica
    }
}
```

Repare que não é mais obrigatório implementar a interface `Interceptor`, basta criar a classe e usar as anotações acima.

###Definindo quando interceptar

No exemplo acima todas as requisições são interceptadas. Podemos então definir que iremos interceptar apenas os métodos que possuem uma anotação chamada `@Audit`. Para isso basta implementar um método que retorne um `boolean`com a condição necessária e anotá-lo com `@Accepts`.

```java
    @Accepts
    public boolean accepts(ControllerMethod method) {
        return method.containsAnnotation(Audit.class);
    }
```

No VRaptor4 também temos outra maneira de definir a condição de aceitação. O exemplo acima é um caso bem comum e acabamos tendo de repetir esse código muitas vezes. Para essas situações você pode usar a annotation `@AcceptsWithAnnotations`. 

```java
@AcceptsWithAnnotations(Audit.class)
public class AuditInterceptor {
	
    @AroundCall
    public void around(SimpleInterceptorStack stack){
        stack.next();
    }
}
```


###Como garantir ordem: after e before

Se é preciso garantir a ordem de execução de um conjunto de interceptors, você pode usar os atributos `after` e `before` da anotação `@Intercepts`. Suponha que o `PrimeiroInterceptor` tenha que rodar antes do `SegundoInterceptor`, então você pode configurar isso tanto com:

```java
@Intercepts(before=SegundoInterceptor.class)
public class PrimeiroInterceptor {
    ...
}
```

quanto com:

```java
@Intercepts(after=PrimeiroInterceptor.class)
public class SegundoInterceptor {
    ...
}
```

Você pode especificar mais de um Interceptor:

```java
@Intercepts(after={PrimeiroInterceptor.class, SegundoInterceptor.class},
            before={QuartoInterceptor.class, QuintoInterceptor.class})
public class TerceiroInterceptor {
    ...
}
```

O VRaptor lançará uma exception se existir um ciclo na ordem dos interceptors, então tenha cuidado.

###Interagindo com os interceptors do VRaptor

O VRaptor possui sua própria sequência de interceptor, e você pode definir a ordem dos seus interceptors baseados na do VRaptor.

Aqui estão os principais interceptors do VRaptor e o que eles produzem:

* `ControllerLookupInterceptor` - o primeiro interceptor. Procura o ControllerMethod correto, que será passado como argumento nos métodos `accepts()` e `intercept()`. É o after padrão.

* `ParametersInstantiatorInterceptor` - instancia os parâmetros do método baseado no request. Os parâmetros estarão disponíveis via `MethodInfo#getParameters()`.

* `InstantiateInterceptor` - instancia o controller, que será passado como último parâmetro do método `intercept()`.

* `ExecuteMethodInterceptor` - executa o `ControllerMethod`. O retorno do método estará disponível via `MethodInfo#getResult()`. É o before padrão.

* `OutjectResult` - inclui o retorno do `ResourceMethod` na view.

* `ForwardToDefaultViewInterceptor` - redireciona (forward) para a jsp padrão se nenhuma outra view foi usada.

Se você precisa executar um interceptor após o `ExecuteMethodInterceptor`, você <strong>deve</strong> setar o atributo `before`, para evitar ciclos. O `ForwardToDefaultViewInterceptor` é um bom valor, já que nenhum outro interceptor pode rodar depois dele:

```java
@Intercepts(after=ExecuteMethodInterceptor.class,
            before=ForwardToDefaultViewInterceptor.class)
```