# Bases de datos
Un sistema gestor de base de datos (SGBD), es un software que gestiona una o más bases de datos y nos permite explotar la información almacenada en ellas de una forma relativamente simple.

Ejemplos de SGBD: Oracle, MySql, Sqlite, MS Sql server, Postgress

***

<img height="250" alt="image" src="https://github.com/user-attachments/assets/25461875-491b-47e7-855f-9ceef2bb8988" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/0591a75b-9c1a-4079-98b4-db0f792667e8" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/a1d55ffb-5d35-458e-b5f5-3270e4645211" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/49d32089-679a-437d-95e7-c0d4be72691a" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/727effbd-bcd8-44ef-a8c5-d664f5535cc7" />
<img height="250" alt="image" src="https://github.com/user-attachments/assets/7e661768-4e05-4103-83f6-1f6448ed59e7" />

## Herramientas de gestion de bases de datos
Ahora para ver los datos y hacer consultas por medio de una interfaz gráfica, utilizamos algunas herramientas como HeidiSql, Dbaver, Sql server Studio.


<img width="171" height="180" alt="image" src="https://github.com/user-attachments/assets/b931bf22-6b50-4a4c-aa7e-46483fb5f09d" />
<img width="341" height="174" alt="image" src="https://github.com/user-attachments/assets/ca466d22-102b-4976-b8a3-769551bcf218" />
<img width="303" height="180" alt="image" src="https://github.com/user-attachments/assets/386daa1a-bf33-4192-be20-ff00c3bc1750" />
<img width="311" height="180" alt="image" src="https://github.com/user-attachments/assets/c1c56d91-7029-4544-8883-eecb5400c206" />
<img width="372" height="99" alt="image" src="https://github.com/user-attachments/assets/8bb2d829-355c-4ef2-9f6d-e294d98efad5" />

Algunas de estas herramientas nos permiten conectarnos a varios gestores de base de datos o motores de base de datos.

Para nuestras prácticas usaremos HeidiSql





## Estructura 
- Tabla
- Registro
- Campo

Ejemplos de tablas

## DDL, DML, DCL

El lenguaje de definición de datos (DDL) describe la parte de SQL que crea, altera y suprime objetos de base de datos. Estos objetos de base de datos incluyen esquemas, tablas, vistas, secuencias, catálogos, índices, variables, máscaras, permisos y alias.

El lenguaje de manipulación de datos (DML) describe la parte de SQL que manipula o controla los datos.

Como administrador de seguridad de la base de datos, utiliza los comandos SQL del lenguaje de control de datos (DCL) para controlar el acceso de usuario a los objetos de base de datos y a su contenido.
La seguridad comienza con el usuario administrativo. Como usuario administrativo, debe crear y autorizar a otros usuarios. Cuando crea usuarios por primera vez, no pueden ver o hacer nada. Cuando otorga a los usuarios más privilegios, ellos pueden acceder a más objetos de base de datos.

Cuando crea usuarios, de forma predeterminada, ellos solo tienen acceso a las vistas del sistema. Con estas vistas, ellos pueden recuperar listas de objetos de base de datos de usuario y seleccionar datos dentro de esos objetos. Como la seguridad también se compila en estas vistas de sistema, la lista de objetos de base de datos que puede ver un usuario depende de los privilegios de seguridad del usuario

### Referencias
https://www.ibm.com/docs/es/i/7.5.0?topic=programming-data-definition-language
https://www.ibm.com/docs/es/i/7.5.0?topic=programming-data-manipulation-language
https://www.ibm.com/docs/es/psfa/7.1.0?topic=categories-data-control-language