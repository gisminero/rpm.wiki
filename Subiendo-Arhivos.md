# Introduccion
## Paso 1 - editar el web.config
Para esto se debe abrir el editor de texto con privilegios de administrador.
Se debe editar el archivo, en el path:
`C:\inetpub\wwwroot\DNN\web.config`
luego debemos ir a la línea numero 162 (aproximadamente). y modificar la propiedad **maxRequestLength** y le seteamos el valor 65536

` <httpRuntime targetFramework="4.7.2" shutdownTimeout="120" executionTimeout="36000" useFullyQualifiedRedirectUrl="true" maxRequestLength="65536" requestLengthDiskThreshold="81920" maxUrlLength="2048" requestPathInvalidCharacters="&lt;,&gt;,*,%,:,\,?" enableVersionHeader="false" requestValidationMode="2.0" fcnMode="Single" />`

y guardamos el archivo
## Paso 2 - Descargar el archivo de xfile
Xfile es un modulo que permite subir archivos al servidor, para ello se debe descargar este complemento en este [link ](https://discoverxmodpro.com/Book/Chapter/Implementing-File-Uploads) o este otro [link2](http://reflectmediagroup.com/Products/XMod-Pro-Plugins/Details/prodid/7)
## Paso 3 - Instalar el modulo Xmod 
---Imagenes

![paso 3 - 1](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%201.png)
![Paso 3 - 2](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%202.png)
![Paso 3 - 3](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%203.png)
![paso 3 -4](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%204.png)
![Paso 3 - 5](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%205.png)
![Paso 3 - 6](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%206.png)
![Paso 3 -7 ](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%207.png)
## Paso 4 - Modificar web.config
Ahora se debe agregar las siguientes lineas de codigo al archivo modificado en el paso 1
`<resizer>
    <plugins>
      <remove name="SizeLimiting" />
    </plugins>
  </resizer>`

ESTO ESTA SIN TERMINAR

## Paso 5 - Definir RMG
Es necesario agregar este codigo: `<register tagprefix="rmg" namespace="reflect.xile" assembly="reflect.xile" />` arriba de la etiqueta `<AddForm>`. Para hacer esto es recomendable abrir el archivo del form desde el Form Contorller de XmodPro, dado que este te renderiza las etiquetas `<AddForm>` no siendo este el caso de los editores de texto.

## Paso 6 - Deifnir las propiedades de la tag de imagen
Para esto se puede seguir este [link](https://discoverxmodpro.com/Book/Chapter/Implementing-File-Uploads#Seller_Profile). O guiarse por esta imagen:
![Propiedades de imagen](https://raw.githubusercontent.com/gisminero/rpm/diegoc/imagenesWiki/instalando%20xile%208.png)




