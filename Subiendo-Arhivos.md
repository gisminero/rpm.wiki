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

![paso 3 - 1](https://ibb.co/LRCxBC0)
![Paso 3 - 2](https://drive.google.com/file/d/1QUjisEjvx5Jr394cwbBHErzDpeHH2nzh/view?usp=sharing)
![Paso 3 - 3](https://drive.google.com/file/d/1p3kasw1BRt5DVX-xz8kF0ZhLsyhQLk3P/view?usp=sharing)
![paso 3 -4](https://drive.google.com/file/d/1BDi7GyaXkd6fCcyZ3i2NM2gaPKUrSu4o/view?usp=sharing)
![Paso 3 - 5](https://drive.google.com/file/d/1_839Z_Dw9wDRw7gBZMOK0TMQi2E31UcX/view?usp=sharing)
![Paso 3 - 6](https://drive.google.com/file/d/17nPTR_7uIcnFhUqUadV-ghv6iXTGmsIh/view?usp=sharing)
![Paso 3 -7 ](https://drive.google.com/file/d/1R914EtRw9UnOqF0cfPsJ_Hc6yRX9Mvtt/view)
## Paso 4 - Modificar web.config
Ahora se debe agregar las siguientes lineas de codigo al archivo modificado en el paso 1
`<resizer>
    <plugins>
      <remove name="SizeLimiting" />
    </plugins>
  </resizer>`
