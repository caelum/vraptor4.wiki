Sempre que um parâmetro é recebido, é necessário ter um conversor. O VRaptor já possui registrado conversores para todos os tipos definidos na `Java Language Specification`. Para os tipos primitivos, caso o parêmtro seja recebido como `null`, será retornado o valor padrão do campo. Por exemplo, se você receber um `int` cujo valor seja `null`, o converter irá retornar `0`.

BigDecimal, Double e Float localizados

São suportados utilizando o padrão de localização da sua aplicação.

Calendar, Date e Joda-time

Calendar e Date são suportados por padrão usando a localização da sua aplicação.

Definindo a localização (Locale) da aplicação

	<context-param>
		<param-name>javax.servlet.jsp.jstl.fmt.locale</param-name>
		<param-value>pt_BR</param-value>
	</context-param>
