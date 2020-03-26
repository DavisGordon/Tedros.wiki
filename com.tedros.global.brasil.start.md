# The App Start package

This package contains the **AppStart** class which implements **ITApplication**.

The **TedrosContext** will scan all class annotated with _@TApplication_ at Tedros start phase and delegate then to the **TedrosAppManager**.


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