# Introduccion
## Paso 1 - editar el web.config
Para esto se debe abrir el editor de texto con privilegios de administrador.
Se debe editar el archivo, en el path:
`C:\inetpub\wwwroot\DNN\web.config`
luego debemos ir a la línea numero 162. y modificar la propiedad **maxRequestLength** y le seteamos el valor 65536

` <httpRuntime targetFramework="4.7.2" shutdownTimeout="120" executionTimeout="36000" useFullyQualifiedRedirectUrl="true" maxRequestLength="65536" requestLengthDiskThreshold="81920" maxUrlLength="2048" requestPathInvalidCharacters="&lt;,&gt;,*,%,:,\,?" enableVersionHeader="false" requestValidationMode="2.0" fcnMode="Single" />`

y guardamos el archivo
## Paso 2 - Descargar el archivo de xfile
Xfile es un modulo que permite subir archivos al servidor, para ello se debe descargar este complemento en este [link ](https://discoverxmodpro.com/Book/Chapter/Implementing-File-Uploads) o este otro [link2](http://reflectmediagroup.com/Products/XMod-Pro-Plugins/Details/prodid/7)
## Paso 3 - Instalar el modulo Xmod 
---Imagenes
## Paso 4 - Modificar web.config
Ahora se debe agregar las siguientes lineas de codigo al archivo modificado en el paso 1
`<resizer>
    <plugins>
      <remove name="SizeLimiting" />
    </plugins>
  </resizer>`
