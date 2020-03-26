# Packages structure for a new app project. 

In this example we are using the Global Brasil app with the person module an app can have many modules and which module will have this some structure.


| Package | Description |
|:---       |:---     |
|com.tedros.global.brasil.module.pessoa|package with the class that inherits from TModule responsible for initializing the view|
|com.tedros.global.brasil.module.pessoa.form|package with custom forms|
|com.tedros.global.brasil.module.pessoa.icon|package with classes that will display application icons in the tedros box menu|
|com.tedros.global.brasil.module.pessoa.model|package with models to be used to generate forms in views|
|com.tedros.global.brasil.module.pessoa.process|package with the processes to be used for communication with the backend|
|com.tedros.global.brasil.module.pessoa.table|package with customized components to be used in TableViews|
|com.tedros.global.brasil.module.pessoa.trigger|package with triggers to be executed in some fields of the screen|
|com.tedros.global.brasil.module.pessoa.validator|package with validators|
|com.tedros.global.brasil.start|package with the AppStart.java class with the configuration of the modules and menus to be presented when tedros-box starts.|