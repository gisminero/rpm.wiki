# En esta pagina vamos a crear el loguin de la aplicación
## Paso 1  
Crear una pagina con el nombre "loguin" o cualquier otro; y luego darle perimisos para que todos los usuarios la puedan ver. Para esto se debe estar logueado como un usuarios con privilegios de administrador en DNN, y acceder al menu de la izquierda -> Paginas (primer icono)-> luego seleccionar la pagina que acabamos de crear -> ir a la pestaña "Permisos" y marcar la opcion "all users" y "view".
## Paso 2 
Se debe configurar la pagina de login dentro del dnn. Es decir, definir la pagina de bienvenida para los usuarios que ingresan via url.
Para esto se debe estar logueado como un usuarios con privilegios de administrador en DNN, y acceder al menu de la izquierda -> click en el engranaje (Configuracion dle sitio)->(pestaña) comportamiento del sitio -> (pestaña) Paginas predeterminadas -> luego buscar "pagina de inicio de Sesion" y elegir la pagina de hemos creado en el paso anterior.
## Paso 3 
Ir a la pagina de loguin, recien creada y agregarle el modulo de xmodpro para trabajar en él.
## Paso 4
Luego, seleccionar el modulo de xmodpro recien agregado e ir al Control Panel, y luego ir a Manage Form, despues buscar el "Admin_Classified_Seller" y duplicarlo, luego cambiar el nombre por otro, en mi caso se llama "Singup_Productores".
## Paso 5
agregar el form "Singup_Productores" a la pagina donde se esta ejecutando y probar que ande el form. Para ello se debe llenar el primer select con todos los usuarios actuales del sistema (esto se cambia a continuacion).
Esto ya lo trae la version que estamos usando
## Paso 6
Abrir el formulario "Singup_Productores" mediante el editor de texto y buscar el tag `<DropDownList Id="UserID" CssClass="form-control required-field" DataField="UserID" DataSourceId="cds_Users" DataTextField="Username" DataValueField="UserID" AppendDataBoundItems="true" DataType="int32">
          <ListItem Value="">- Please Select -</ListItem>
        </DropDownList>` . Luego comentamos esa tag o la reemplazamos por esta otra. `<TextBox ID="UserID" DataField="UserID" DataType="Int32" ReadOnly="True" Visible="True" />` , luego le cambiaremos la propiedad Visible="True".
## Paso 7
Tener instalado Xile desde aca 
## Paso 8
Descargar el codigo de la pagina de xmodpro book y luego reemplazar el codigo actual
