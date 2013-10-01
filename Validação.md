O VRaptor possui validação com o Bean Validation. Basta você anotar seu modelo definindo as _constraints_.

	public class Cliente {
	@NotEmpty @Size(min=10, max=50) private String nome;
	
	@Past private Date nascimento;
	}

	public void cadastrar(@NotNull @Valid Cliente cliente) {
		// em caso de erros irá redirecionar para a página de formulário
		validation.onErrorForwardTo(this).formulario(); 
	}

Dependências

Para ativar a validação é necessário ter no classpath alguma implementação para o Bean Validator. Se você optar por usar o Hibernate validator em seu projeto maven, basta incluir no classpath o artefato:

	<dependency>
		<groupId>org.hibernate</groupId>
		<artifactId>hibernate-validator-cdi</artifactId>
		<version>5.0.1.Final</version>
	</dependency>

Criando validações customizadas

Com o Bean Validator você pode criar anotações com suas validações customizadas. Se você quer, por exemplo, validar se o login de um usuário já está em uso, basta criar o código abaixo:

	public @interface LoginAvailable {
		String message() default "O login escolhido já existe.";
	}

	public class LoginAvailableValidator implements ConstraintValidator<LoginAvailable, User> {
		
		@Inject private UserDao userDao;

		public boolean isValid(User user, ConstraintValidatorContext context) {
			return !userDao.containsUserWithLogin(user.getLogin());
		}
	}

Note no código que é possível injetar qualquer componente gerenciável pelo CDI, que pode ser uma DAO ou qualquer outro componente.
