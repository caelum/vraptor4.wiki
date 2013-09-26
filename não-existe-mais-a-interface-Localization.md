No lugar de receber a `Localization`, e chamar o método `.getLocale()` ou `.getBundle()`, 
<br>agora você pode injetar diretamente esses elementos, algo como:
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