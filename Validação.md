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

Para ativar a validação é necessário ter no classpath alguma implementação para o Bean Validator.

* explicar como adicionar o hibernate-validator e hibernate-validator-cdi
* explicar como usar as factories embedded.