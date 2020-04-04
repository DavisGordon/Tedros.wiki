# The App Start package

For each app project has one start package.

Example: com.tedros.global.brasil.start

This package contains the **AppStart** class which implements **[ITApplication](https://davisgordon.github.io/Tedros/javadoc/com/tedros/core/context/ITApplication.html)**.

The **TedrosContext** will scan all class annotated with _[@TApplication](https://davisgordon.github.io/Tedros/javadoc/com/tedros/core/annotation/TApplication.html)_ at Tedros start phase and delegate then to the **[TedrosAppManager](https://davisgordon.github.io/Tedros/javadoc/com/tedros/core/context/TedrosAppManager.html)**.


```java
/**
 * The app start class.
 * 
 * @author Davis Gordon
 * */
@TApplication(name="#{app.name}", universalUniqueIdentifier=TConstant.UUI,
module = {	@TModule(type=CadastroDePessoaModule.class, name="#{label.person}", menu="#{menu.pessoa}", 
					icon=PessoaIconImageView.class, menuIcon=PessoaMenuIconImageView.class)})
@TResourceBundle(resourceName={"Labels"})
@TSecurity(id="T_APP_GLOBAL_BRASIL", appName = "#{app.name}", allowedAccesses=TAuthorizationType.APP_ACCESS)
public class AppStart implements ITApplication {

	@Override
	public void start() {
		//Will run when the app start
		
	}	
}
```

* **[@TResourceBundle](https://davisgordon.github.io/Tedros/javadoc/com/tedros/core/annotation/TResourceBundle.html)** define the properties file name to be used for the app labels and text internationalized.
* **[@TSecurity](https://davisgordon.github.io/Tedros/javadoc/com/tedros/core/annotation/security/TSecurity.html)** security definitions to be allowed by the user.
