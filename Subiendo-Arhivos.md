# Introduccion
## Paso 1 - editar el web.config
Para esto se debe abrir el editor de texto con privilegios de administrador.
Se debe editar el archivo, en el path:
`C:\inetpub\wwwroot\DNN\web.config`
luego debemos ir a la línea numero 162. y modificar la propiedad **maxRequestLength** y le seteamos el valor 65536

` <httpRuntime targetFramework="4.7.2" shutdownTimeout="120" executionTimeout="36000" useFullyQualifiedRedirectUrl="true" maxRequestLength="65536" requestLengthDiskThreshold="81920" maxUrlLength="2048" requestPathInvalidCharacters="&lt;,&gt;,*,%,:,\,?" enableVersionHeader="false" requestValidationMode="2.0" fcnMode="Single" />`

y guardamos el archivo
## Paso 2 - 