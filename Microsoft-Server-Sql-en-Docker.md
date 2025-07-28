# Sql server en Docker
Cuando se usa el ecosistema dotnet, se usa la dupla C# y MS Sql, las herramientas son fáciles de usar. Por ello es necesario darle un vistazo, para esto lo instalaremos en Docker.

# Instalación
Abra cmd y ejecute
```
docker pull mcr.microsoft.com/mssql/server:2022-latest
```
Esto descargara la imagen oficial de Microsoft, una vez que se descargo vera en su docker en la sección de imagenes algo como esto:

<img width="426" height="63" alt="image" src="https://github.com/user-attachments/assets/d007f072-1559-4dbc-b6a2-facb661dc8cc" />

De click en el botón de Run, abrira un cuadro de dialogo

<img width="807" height="580" alt="image" src="https://github.com/user-attachments/assets/5394f570-75cd-45af-83ba-410e92cfc4fd" />

De click en la flecha abajo para que muestre la opciones de arranque de contenedor

<img width="701" height="669" alt="image" src="https://github.com/user-attachments/assets/45060d2b-aa12-422d-9c12-688a123a285d" />

Llenelo con los siguientes datos:

- Container name: ms_sql (Puede colocar algun otro solo hagalo en snake_case)
- Host port: 1433 (Puedo cambiarlo solo recuerde el puerto a usar)

Variables de entorno
- ACCEPT_EULA=Y 
- MSSQL_SA_PASSWORD=SqlBasico2025# (Puede colocar la que quiera solo debe cumplir las condiciones de contraseña segura, vea la referencia)

<img width="672" height="714" alt="image" src="https://github.com/user-attachments/assets/ce1030ad-3b5b-41f3-9371-1fc83ddab041" />

De click en Run, espere unos segundo para que arranque el contenedor, en el apartado de Contenedores vera que ya esta corriendo el contenedor

<img width="1114" alt="image" src="https://github.com/user-attachments/assets/f39111f3-d288-4be9-81ee-22ded0b3c0d8" />

# SQL Server Mangement Studio
Descargue de  instale SQL Server Mangement Studio

<img width="886" alt="image" src="https://github.com/user-attachments/assets/202ce211-7823-46c6-baa7-ed40f7071fc9" />

Ejecutara el Visual Installer

<img width="513" height="307" alt="image" src="https://github.com/user-attachments/assets/3c873a99-0931-42c9-830e-6e6738afc3b8" />

<br/>
<img width="491" height="357" alt="image" src="https://github.com/user-attachments/assets/75ebdd4a-a610-44a2-aff8-f282a49e0a26" />

<br/>
<img width="524" height="312" alt="image" src="https://github.com/user-attachments/assets/8a032b18-9787-4023-bfda-29246fda7954" />

<br/>
De click a instalar y espere

<img width="1297" alt="image" src="https://github.com/user-attachments/assets/f348cca2-6445-42e6-8dbb-4e5c85293378" />

De click en conectar

<img width="167" height="180" alt="image" src="https://github.com/user-attachments/assets/f257a5b0-425e-42b4-b94c-b1358e721a62" />

Llene los datos conforme a al siguiente imagen y sus datos de arranque del contenedor

<img width="514" height="619" alt="image" src="https://github.com/user-attachments/assets/e75a0e7f-f5f7-4e5b-a5b8-40dc34f3b192" />

<img width="748" height="425" alt="image" src="https://github.com/user-attachments/assets/d3333916-d033-4e42-84d7-a52450591dab" />

Ya esta conectado

### Referencias
https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-linux-ver16&preserve-view=true&tabs=cli&pivots=cs1-bash#pullandrun2022
