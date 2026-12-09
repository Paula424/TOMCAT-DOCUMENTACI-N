# **Tomcat: Identificación de archivos de configuración**

## **Localiza en tu instalación de Tomcat los archivos clave:**

### **conf/server.xml**

  Abrimos la terminal de nuestra máquina virtual Ubuntu, y lo primero que haremos es comprobar que existe _server.xml_
  Y comprobamos que efectivamente lo tenemos.

  ```
    ls -lh /etc/tomcat10/server.xml
  ```
  <img width="578" height="30" alt="LocalizarArchivosDeConfig1" src="https://github.com/user-attachments/assets/8ed4233e-88fb-4f58-99ef-92736044d38c" />
  <img width="633" height="54" alt="LocalizarArchivosDeConfig2" src="https://github.com/user-attachments/assets/fb9a6c5a-72fc-4539-8565-9caaee06e96c" />

  
### **conf/web.xml**

  Ahora comprobaremos que existe _web.xml_
  Y efectivamente lo tenemos.

  ```
    ls -lh /etc/tomcat10/web.xml
  ```
  <img width="543" height="42" alt="LocalizarArchivosDeConfig3" src="https://github.com/user-attachments/assets/d7295ec6-f44b-42b2-8bc3-2ab95050eb02" />
  <img width="637" height="61" alt="LocalizarArchivosDeConfig4" src="https://github.com/user-attachments/assets/e49df545-4a6b-435d-8a06-3ae5db506e9d" />

### **conf/tomcat-users.xml**
  Y comrpbamos _tomcat-users.xml_
  Y si existe.

  ```
    ls -lh /etc/tomcat10/tomcat-users.xmlç
  ```
  <img width="633" height="34" alt="LocalizarArchivosDeConfig5" src="https://github.com/user-attachments/assets/394e8b93-55cd-49f5-8386-53d19c453b9c" />
  <img width="639" height="45" alt="LocalizarArchivosDeConfig6" src="https://github.com/user-attachments/assets/35582430-2ae1-4b24-a91a-a41ee6472527" />
  
  
### **conf/context.xml**
  Y por ultimo comprobamos este _context.xml_
  Y si lo tenemos.

  Y lo que me di cuenta al comprobar todos que literalmente se hacen con el mismo comando pero cambiando el nombre del archivo _xml_ que queremos buscar.

  ```
    ls -lh /etc/tomcat10/context.xml
  ```
  <img width="574" height="35" alt="LocalizarArchivosDeConfig7" src="https://github.com/user-attachments/assets/1461d899-e932-4898-83c9-4f6a519a07d5" />
  <img width="643" height="50" alt="LocalizarArchivosDeConfig8" src="https://github.com/user-attachments/assets/4f2dba89-a386-4202-afda-16a868ab49ee" />


## **Explica la función de cada archivo y qué elementos se pueden configurar.**

### **server.xml**

  Es el archivo principal de configuración de Tomcat. Permite configurar el servidor, los servicios, los conectores, los puertos y los hosts virtuales.


  El siguiente comando mostrará los elementos principales del archivo.

  ```
    sudo grep -nE '<Server|<Service|<Connector|<Engine|<Host|<Context|</server>' /etc/tomcat10/server.xml
  ```
  <img width="1199" height="388" alt="Server1" src="https://github.com/user-attachments/assets/940a7834-07c1-472b-a2be-6c356cd3c0bd" />

  Y podemos usar este otro comando para ver más a fondo el contenido de nuestro archivo _xml_.

  ```
    sudo less /etc/tomcat10/server.xml
  ```
  <img width="626" height="28" alt="Server2" src="https://github.com/user-attachments/assets/edfdce72-3a0e-4072-b981-52de722eb2a9" />
  <img width="1182" height="752" alt="Service3" src="https://github.com/user-attachments/assets/084635b5-b459-40f9-a75e-0f7295619ba3" />


### **web.xml**

  Es el descriptor de despliegue general de Tomcat. Contiene configuraciones predeterminadas para las aplicaciones web, como los servlets, filtros, páginas de bienvenida y páginas de error.


  El siguiente comando al igual que e anterior muestra los elementos principales.
  
  ```
    sudo grep -nE '<servlet>|<servlet-mapping>|<filter>|<filter-mapping>|<welcome-file-list>|<error-page>' /etc/tomcat10/web.xml
  ```
  <img width="1199" height="59" alt="Web1" src="https://github.com/user-attachments/assets/716c1ff0-11bd-4c7a-937a-21afe1ed1423" />
  <img width="327" height="407" alt="Web2" src="https://github.com/user-attachments/assets/9f573aa4-3a0a-49cb-a9ac-a46e45725390" />

  Para ver mas elemnetos de este.

  ```
    sudo less /etc/tomcat10/web.xml
  ```
  <img width="676" height="26" alt="Web3" src="https://github.com/user-attachments/assets/3d7e7bf3-516e-40e2-9e82-bb6077da1b00" />
  <img width="1222" height="723" alt="Web4" src="https://github.com/user-attachments/assets/95dcc9af-5314-4340-94f8-3be66ae06775" />


### **tomcat-users.xml**

  Este archivo permite definir usuarios, contraseñas y roles para administrar el acceso a determinadas aplicaciones de Tomcat, como Manager y Host Manager.


  Como los anteriores, para v er los elementos principales.

  ```
    sudo grep -nE '<role|<user|</tomcat-users>' /etc/tomcat10/tomcat-users.xml
  ```
  (Me di cuenta que en la captura ahy un error puse uuser en vez de user, y cuando lo corregio para que me salier en la tereminal se me olvidó hacerle capura pero es con user no con uuser)

  <img width="1024" height="46" alt="tomcatUsers1" src="https://github.com/user-attachments/assets/ca47d927-9b0e-475a-a96a-a810df31d278" />
  <img width="366" height="96" alt="tomcatUsers2" src="https://github.com/user-attachments/assets/76417395-9f55-4993-9fd6-40ca78f80200" />

  Para ver otros elementos.
  
  ```
    sudo less /etc/tomcat10/tomcat-users.xml
  ```
  <img width="703" height="48" alt="tomcatUsers3" src="https://github.com/user-attachments/assets/d3b557e2-c69a-466f-9380-a301e88183d9" />
  <img width="1113" height="716" alt="tomcatUsers4" src="https://github.com/user-attachments/assets/508ef2af-4acb-49b9-9a9a-49987375e9fa" />


  
### **context.xml**

  Este archivo contiene la configuración predeterminada de los contextos de las aplicaciones web. Permite configurar aspectos como los recursos, las sesiones y otros parámetros de funcionamiento de las aplicaciones.

  Para ver los elementos principales.
  
  ```
    sudo grep -nE '<Context|<Resource|<WatchedResource|<Manager|</Context>' /etc/tomcat10/context.xml
  ```
  <img width="1212" height="61" alt="context1" src="https://github.com/user-attachments/assets/fd78c781-a973-4876-99d7-da1c235b818a" />
  <img width="743" height="133" alt="context2" src="https://github.com/user-attachments/assets/8cce598b-14b6-44ac-83e8-42765175ad8a" />

  Para ver otros elementos.

  ```
    sudo less /etc/tomcat10/context.xml
  ```
  <img width="659" height="42" alt="context3" src="https://github.com/user-attachments/assets/ee46a564-c3cb-4ad2-8e35-1ca2ab22356f" />
  <img width="1152" height="711" alt="context4" src="https://github.com/user-attachments/assets/5f6a04f7-73e6-45be-84fb-d8ed41b70921" />



## **Realiza un mapa visual de las dependencias entre ellos.** 

<img width="1013" height="628" alt="Diagrama" src="https://github.com/user-attachments/assets/c21f7d06-50c4-4dec-adc8-f27e66ae59b7" />

  * **server.xml** configura el funcionamiento general del servidor.
  * **web.xml** establece configuraciones generales para las aplicaciones web.
  * **tomcat-users.xml** define los usuarios y roles que pueden utilizarse para controlar el acceso.
  * **context.xml** establece configuraciones predeterminadas para los contextos de las aplicaciones.
  
    
  Los archivos no se llaman directamente entre sí en todos los casos: el mapa representa su relación dentro de la configuración de Tomcat.

  



    

  


    






  
    

  
