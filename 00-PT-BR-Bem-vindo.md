# Bem-vindo

O VRaptor é um framework de alta produtividade e desenvolvimento rápido e fácil para sistemas Web em Java. E tudo isso incentivando as boas práticas de desenvolvimento.

É um framework MVC _opensource_ e brasileiro com uma grande comunidade de desenvolvedores e usuários e com documentação em português. A nova versão (4.x) foi quase totalmente reescrita, e agora se tornou ainda mais simples de usar do que antes.

Dentre as principais novidades, o VRaptor 4 agora conta com amplo suporte as especificações Java EE 7, tendo o [CDI 1.1](http://www.cdi-spec.org/). Você pode usá-lo com um mínimo de dependências em um Application Server, ou em um Servlet Container bastando incluir uma implementação de CDI.

Siga a Documentação de Referência:

1. [Para começar](#inicio)
  1. [Requisitos](#requisito)
  2. [Desenvolvendo seu primeiro projeto com VRaptor](#primeiroprojeto)
    1. [Desenvolvendo com Maven](#maven)
    2. [Desenvolvendo com Eclipse Kepler+](#eclipse)
    3. [Desenvolvendo com NetBeans 7.4+](#netbeans)
2. [Aprendendo a se situar](#situar)
3. [Pronto para saber mais?](#sabermais)


## <a name="inicio"/>Para começar

### <a name="requisito"/>Requisitos

Para começar o desenvolvimento é preciso possuir um ambiente [Java 7 (JDK 1.7)](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) e suporte ao [CDI 1.1](http://www.cdi-spec.org/).

Atualmente, pode-se usar os seguintes Servidores de Aplicação:
- Glassfish 4+
- WildFly 8+

Ou os seguintes Servlet Containers:
- Tomcat 7+ 
- Jetty 8+

> ATENÇÃO! Ao usar um Servlet Container, é preciso adicionar os jars do Weld 2.x, além do seguinte listener em seu web.xml:

> ```xml
> 	<listener>
> 		<listener-class>org.jboss.weld.environment.servlet.Listener</listener-class>
> 	</listener>
> ```


> ATENÇÃO! O WildFly possui uma restrição para a classe `MutableResponse`. Para contornar isso você precisa adicionar o seguinte parâmetro no arquivo `standalone.xml` na tag `servlet-container` do subsystem `undertown`:

> ```xml
>   allow-non-standard-wrappers="true"
> ```

### <a name="primeiroprojeto"/>Desenvolvendo seu primeiro projeto com VRaptor =)

Antes de mais nada, é preciso dizer que a maneira mais simples de se trabalhar é utilizando [Maven](http://pt.wikipedia.org/wiki/Apache_Maven), seja via linha de comando, ou via interface gráfica de sua IDE favorita.

Mas caso você prefira, poderá prosseguir criando um projeto Web normal usando [Eclipse](www.eclipse.org/downloads/), [NetBeans](https://netbeans.org/downloads/).

Portanto siga um dos tutoriais abaixo, de sua preferência, para desenvolver seu primeiro projeto com VRaptor:
- [Desenvolvendo com Maven](#maven)
- [Desenvolvendo com Eclipse Kepler ou superior](#eclipse)
- [Desenvolvendo com NetBeans 7.4 ou superior](#netbeans)

#### <a name="maven"/>Desenvolvendo com Maven

Desenvolver com o Maven é a opção mais simples, pois ele irá gerenciar todas as dependências para você. No entanto é importante que você tenha um conhecimento básico de Maven.

Você pode baixar da área de downloads o projeto `vraptor-blank-project`. Ele possui já toda a estrutura pronta para usar com as dependências declaradas no `pom.xml`. Todas as IDEs mais modernas já possuem suporte nativo ao Maven, então basta você importar o projeto na sua IDE preferida e iniciar o projeto.

Você também pode criar um projeto novo usando o archetype `maven-archetype-webapp`. Depois do projeto criado, basta adicionar a seguinte dependência no seu projeto:

```xml
<dependency>
    <groupId>br.com.caelum</groupId>
    <artifactId>vraptor</artifactId>
    <version>4.0.0-beta-3</version> <!--or the latest version-->
</dependency>
```


#### <a name="eclipse"/>Desenvolvendo com Eclipse Kepler+

//Tutorial Olá Mundo com Eclipse + Configuração e Download do vraptor4-blank-eclipse

#### <a name="netbeans"/> Desenvolvendo com Netbeans 7.4+

//Tutorial Olá Mundo com Netbeans + Configuração e Download do vraptor4-blank-netbeans

## <a name="situar"/>Aprendendo a se situar

//Explicação leve e resumida de como o VRaptor funciona internamente e suas convenções

## <a name="sabermais"/>Pronto para saber mais?

//Disponibilizar links para saber mais sobre Componentes, Rest, Interceptadores, etc + Configuração e Download do musicjungle
