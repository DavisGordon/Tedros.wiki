# App model package

This package contais all model view class of the module.

A model view class wraps a model to build a screen and bind their fields with the properties in the model.


### To understand the concepts:

* model is a not persistent pojo class and must inherit ITModel
* entity is a persistent class and must inherit TEntity
* model view class is a model wrapper to build a view without persistence behavior and must inherit TModelView
* entity model view is a entity wrapper to build a view with persistence behavior and must inherit TEntityModelView

The fields of the entity class and model view class must have the same name to the bind works and correspondent types too.

List of compatible types between a model and a model view class. 

Building a model view example:

Create a model:

### Login.class

```java
public class Login implements ITModel {

	private String user;
	private String password;
	private String language;
	
	private TProfile profile;

        // Getters and Setters
}
```
Build the model view with the same fields of the model, we can ignore some fields with @TIgnoreField or omitting it. 
Take a look at the properties types  the diference is here int the model we use the standard java types and on the model view class we use javafx properties types, see the list above with compatible types between then.

### LoginModelView.class

```java

@TPresenter(modelClass=Login.class, behavior=@TBehavior(type=LoginBehavior.class), 
	decorator=@TDecorator(type=LoginDecorator.class, saveButtonText="#{tedros.validateUser}", viewTitle="#{tedros.login.view.title}"), 
	type = TDynaPresenter.class)
@TEntityProcess(entity=TUser.class, process=TUserProcess.class)
public class LoginModelView extends TModelView<Login> {
	
	private SimpleLongProperty id;
	
	@TFieldBox(alignment=Pos.CENTER_LEFT, node=@TNode(id="t-form", effect=@TEffect(dropShadow=@TDropShadow, parse = true), parse = true))
	@TText(text="#{tedros.login.form.title}", font=@TFont(size=22), 
		textAlignment=TextAlignment.LEFT, node=@TNode(id="t-form-title-text", parse = true))
	private SimpleStringProperty title;
	
	@TLabel(text = "#{tedros.login.user}")
	@TTextField(required=true)
	private SimpleStringProperty user;
	
	@TLabel(text = "#{tedros.login.password}")
	@TPasswordField(required=true)
	private SimpleStringProperty password;
	
	@TLabel(text = "#{tedros.language}")
	@TComboBoxField(items=LanguageBuilder.class, required=true)
	private SimpleStringProperty language;
	
	@TFieldBox(alignment=Pos.CENTER_LEFT, node=@TNode(id="t-form", effect=@TEffect(dropShadow=@TDropShadow, parse = true), parse = true))
	@TText(text="#{tedros.profileText}", font=@TFont(size=14), wrappingWidth=400, 
		textAlignment=TextAlignment.LEFT, node=@TNode(id="t-form-title-text", parse = true))
	private SimpleStringProperty profileText;
	
	@TLabel(text = "#{tedros.profile}")
	@TComboBoxField(firstItemTex="#{tedros.select}",
		node=@TNode(disable=true, parse=true))
	private SimpleObjectProperty<TProfileModelView> profile;
	
	public LoginModelView() {
		super(new Login());
	}
	
	public LoginModelView(Login model) {
		super(model);
	} 
}

``` 


```java
/**
 * The person model view
 * 
 * An entity model view class wraps an entity. 
 * This type describe how the view and the fields must be build and exposed.
 * 
 * @author Davis Gordon
 * */
@TFormReaderHtml
@TForm(name = "#{form.person.title}", showBreadcrumBar=true)
@TEntityProcess(process = TPessoaProcess.class, entity=Pessoa.class)
@TPresenter(type = TDynaPresenter.class,
	behavior = @TBehavior(type = TMainCrudViewWithListViewBehavior.class), 
	decorator = @TDecorator(type = TMainCrudViewWithListViewDecorator.class, 
	viewTitle="#{view.person.name}", listTitle="#{label.select}"))
@TSecurity(id="T_APP_GLOBAL_BRASIL_CAP_PESSOA_PESSOA_FORM", 
	appName = "#{app.name}", moduleName = "#{label.person}", viewName = "#{view.person.name}",
	allowedAccesses={TAuthorizationType.VIEW_ACCESS, TAuthorizationType.EDIT, TAuthorizationType.READ, 
			TAuthorizationType.SAVE, TAuthorizationType.DELETE, TAuthorizationType.NEW})

public class PessoaModelView extends TEntityModelView<Pessoa>{
	
	private SimpleLongProperty id;
	
	/**
	 * A description for the title and the field box
	 * */
	@TTextReaderHtml(text="#{form.person.title}", 
	   htmlTemplateForControlValue="<h2 id='"+THtmlConstant.ID+"' name='"+THtmlConstant.NAME+"' 
           style='"+THtmlConstant.STYLE+"'>"+THtmlConstant.CONTENT+"</h2>",
           cssForControlValue="width:100%; padding:8px; background-color: "+TStyleParameter.PANEL_BACKGROUND_COLOR+";",
	   cssForHtmlBox="", cssForContentValue="")
	@TFieldBox(alignment=Pos.CENTER_LEFT, 
           node=@TNode(id="t-form", effect=@TEffect(dropShadow=@TDropShadow, parse=true), parse = true))
	@TText(	text="#{form.person.title}", font=@TFont(size=22), textAlignment=TextAlignment.LEFT, 
	   node=@TNode(id="t-form-title-text", parse = true))
	private SimpleStringProperty textoCadastro;
	
	/**
	 * A text input description for the person name and a horizontal box with name, last name and nick name
	 * */
	@TReaderHtml
	@TLabel(text="#{label.name}")
	@TTextField(maxLength=60, required = true, 
           textInputControl=@TTextInputControl(promptText="#{label.name}", parse = true), 
	   control=@TControl(tooltip="#{label.name}", parse = true))
	@THBox(	pane=@TPane(children={"nome","sobreNome","apelido"}), spacing=10, fillHeight=true, 
	   hgrow=@THGrow(priority={@TPriority(field="nome", priority=Priority.ALWAYS), 
			   	   @TPriority(field="sobreNome", priority=Priority.ALWAYS),
			   	   @TPriority(field="apelido", priority=Priority.ALWAYS) }))
	private SimpleStringProperty nome;
	
	/**
	 * A text input description for the person last name
	 * */
	@TReaderHtml
	@TLabel(text="#{label.lastname}")
	@TTextField(maxLength=60)
	private SimpleStringProperty sobreNome;
	
	/**
	 * A text input description for the person nick name
	 * */
	@TReaderHtml
	@TLabel(text="#{label.nickname}")
	@TTextField(maxLength=60)
	private SimpleStringProperty apelido;
	
	/**
	 * A text input description for the person occupation
	 * */
	@TReaderHtml
	@TLabel(text="#{label.occupation}")
	@TTextField(maxLength=80)
	private SimpleStringProperty profissao;
	
	/**
	 * A date input description for the person birth date and a horizontal box with birth date and sex
	 * */
	@TReaderHtml
	@TLabel(text="#{label.birthdate}")
	@TDatePickerField(required = false)
	@THBox(pane=@TPane(children={"dataNascimento","sexo"}), spacing=10, fillHeight=true, 
	   hgrow=@THGrow(priority={@TPriority(field="dataNascimento", priority=Priority.ALWAYS), 
	   			   @TPriority(field="sexo", priority=Priority.ALWAYS)}))
	private SimpleObjectProperty<Date> dataNascimento;
	
	/**
	 * A radio group description for the person sex
	 * */
	@TReaderHtml(codeValues={@TCodeValue(code = "F", value = "#{label.female}"), 
                                 @TCodeValue(code = "M", value = "#{label.male}")})
	@TLabel(text="#{label.sex}")
	@THorizontalRadioGroup(required=true, spacing=4, 
	       radioButtons={@TRadioButtonField(text = "#{label.female}", userData = "F"), 
			     @TRadioButtonField(text = "#{label.male}", userData = "M")})
	private SimpleStringProperty sexo;
	
	/**
	 * A text area input description for the person observation
	 * */
	@TReaderHtml
	@TLabel(text="#{label.observation}")
	@TTextAreaField(control=@TControl(prefWidth=250, prefHeight=50, parse = true), maxLength=400, prefRowCount=4)
	private SimpleStringProperty observacao;
	
	/**
	 * A description for the personal additional data sub title and the field box
	 * */
	@TTextReaderHtml(text="#{label.additionaldata}", 
	    htmlTemplateForControlValue="<h2 style='"+THtmlConstant.STYLE+"'>"+THtmlConstant.CONTENT+"</h2>",
	    cssForControlValue="width:100%; padding:8px; background-color: "+TStyleParameter.PANEL_BACKGROUND_COLOR+";",
	    cssForHtmlBox="", cssForContentValue="")
	@TFieldBox(alignment=Pos.CENTER_LEFT, node=@TNode(id="t-form", parse = true))
	@TText(	text="#{label.additionaldata}", font=@TFont(size=22), textAlignment=TextAlignment.LEFT, 
	    node=@TNode(id="t-form-title-text", parse = true))
	private SimpleStringProperty textoDetail;
	
	/**
	 * A description to build a tab pane with detail views to edit 
         * the collections of person documents, contacts and address.
	 * */
	@TDetailReaderHtml(label=@TLabel(text="#{label.document}"), 
			   entityClass=Documento.class, 
			   modelViewClass=DocumentoModelView.class)
	@TTabPane(tabs = {@TTab(text = "#{label.documents}", closable=false,
				content = @TContent(detailView=@TDetailView(field="documentos", 
                                                                            formTitle="#{label.document}", 
									    listTitle = "#{label.document}",
                                                                            propertyType=ITObservableList.class, 
	                                                                    entityClass=Documento.class, 
                                                                  entityModelViewClass=DocumentoModelView.class))),
			  @TTab(text = "#{label.contacts}", closable=false, 
				content = @TContent(detailView=@TDetailView(field="contatos", 
                                                                            formTitle="#{label.contact}", 				  												 
                                                                            listTitle = "#{label.contacts}", 
                                                                            propertyType=ITObservableList.class, 		  													 
                                                                            entityClass=Contato.class, 
                                                                  entityModelViewClass=ContatoModelView.class))),
			  @TTab(text = "#{label.address}", closable=false, 
				content = @TContent(detailView=@TDetailView(field="enderecos", 
                                                                            formTitle="#{label.address}", 															 
                                                                            listTitle = "Endereco", 
                                                                            propertyType=ITObservableList.class, 															 
                                                                            entityClass=Endereco.class, 
                                                                 entityModelViewClass=EnderecoModelView.class)))})
	@TModelViewCollectionType(entityClass=Documento.class, modelViewClass=DocumentoModelView.class)
	private ITObservableList<DocumentoModelView> documentos;
	
	@TDetailReaderHtml(label=@TLabel(text="#{label.contacts}"), 
             entityClass=Contato.class, modelViewClass=ContatoModelView.class)
	@TModelViewCollectionType(entityClass=Contato.class, modelViewClass=ContatoModelView.class)
	private ITObservableList<ContatoModelView> contatos;
	
	@TDetailReaderHtml(label=@TLabel(text="#{label.address}"), 
             entityClass=Endereco.class, modelViewClass=EnderecoModelView.class)
	@TModelViewCollectionType(entityClass=Endereco.class, modelViewClass=EnderecoModelView.class)
	private ITObservableList<EnderecoModelView> enderecos;
	
	/* Used to test if the listener was removed after been used, 
           need to remove comment in the line 365 at TListenerHelp  
	 * 
	@TIgnoreField
	private Timeline tl;
	
	@TIgnoreField
	private EventHandler<ActionEvent> eh;
	*/
	public PessoaModelView(Pessoa entidade) {
		super(entidade);
		/* Used to test if the listener was removed after been used, 
                   need to remove comment in the line 365 at TListenerHelp 
		eh = new EventHandler<ActionEvent>() {
            public void handle(ActionEvent t) {
            	nome.setValue(UUID.randomUUID().toString());
            	//textoCadastro.setValue(RandomStringUtils.randomAlphanumeric(10));
            	documentos.add(new DocumentoModelView(new Documento(RandomStringUtils.randomAlphanumeric(6), "1")));		
            }
        };
		
		tl = TimelineBuilder.create().keyFrames(
	            new KeyFrame(Duration.millis(10000), eh))
	        .cycleCount(Animation.INDEFINITE)
	        .build();
		
		tl.play();*/
	}
	
	@Override
	public void removeAllListener() {
		super.removeAllListener();
	}
	
	public PessoaModelView() {
		super(new Pessoa());
	}
	
	public  PessoaModelView getNewInstance(){
		return new PessoaModelView(new Pessoa());
	}
	
	@Override
	public String toString() {
		return (getNome()!=null)? getNome().getValue() : "";	
	}
		
	@Override
	public int hashCode() {
		return reflectionHashCode(this, null);
	}
	
	@Override
	public boolean equals(Object obj) {
		
		if(obj == null || !(obj instanceof PessoaModelView))
			return false;
		
		PessoaModelView p = (PessoaModelView) obj;
		
		if(getId()!=null && getId().getValue()!=null &&  p.getId()!=null && p.getId().getValue()!=null){
			if(!(getId().getValue().equals(Long.valueOf(0)) && p.getId().getValue().equals(Long.valueOf(0))))
				return getId().getValue().equals(p.getId().getValue());
		}	
		
		if(getNome()!=null && getNome().getValue()!=null &&  p.getNome()!=null && p.getNome().getValue()!=null)
			return getNome().getValue().equals(p.getNome().getValue());
		
		return false;
	}

	// Getters and Setters
}

```