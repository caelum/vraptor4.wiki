<br>
Você pode anotar seu método com `@IncludeParameters` para que todos os <br> 
parâmetros de um método do seu controller sejam inclusos automaticamente na `view`. 

Então, no lugar de fazer algo como:
```Java
    public void filtra(Intervalo intervalo, Representante representante,
            Unidade unidade, BigDecimal valorMaximo, BigDecimal valorMin) {

        // lógica de filtro

        resulte.include("intervalo", intervalo);
        resulte.include("representante", representante);
        resulte.include("valorMaximo", valorMaximo);
        resulte.include("valorMin", valorMin);
```
Agora você pode fazer:
```Java
    @IncludeParameters
    public void filtra(Intervalo intervalo, Representante representante,
            Unidade unidade, BigDecimal valorMaximo, BigDecimal valorMin) {

        // lógica de filtro
```
Todos os parâmetros estarão disponiveis pela jsp com EL: `${intervalo.inicio}` 