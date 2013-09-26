<br>
Umas das principais mudanças do novo interceptor, é que você não precisa <br> 
mais implementar a interface `Interceptor`, basta a annotação `@Intercepts`. <br>
Uma das vantagens da remoção da interface, é que agora você não precisa mais <br>
escrever o método `accept` se ele sempre for retornar `true`, como no exemplo:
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