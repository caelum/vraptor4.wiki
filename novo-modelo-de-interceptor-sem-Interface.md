<br>
Umas das principais mudanças do novo interceptor é que você não precisa mais implementar a interface `Interceptor`,<br> basta ter a annotação `@Intercepts` e utilizar nossas novas anotações de acordo com as convenções que serão explicadas<br> 
aqui. Uma das vantagens da remoção da interface, é que agora você não precisa mais escrever o método `accept` se ele<br> sempre for retornar `true`. Note a seguir um interceptor no modelo anterior:
```Java
@Intercepts(after= ... , before= ...)
public class MeuInterceptor implements Interceptor {

	@Override
	public void intercept(InterceptorStack stack, ControllerMethod method,
			Object instance) throws InterceptionException {
		
                // lógica

		stack.next(method, instance);
	}

	@Override
	public boolean accepts(ControllerMethod method) {
		return true;
	}
```

doing...