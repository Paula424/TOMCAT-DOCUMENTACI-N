# **Tomcat: Investigación y descripción**

## **Instalación de Tomcat**
Instala _Tomcat_ en el sistema de la máquina virtual _(Ubuntu)_.

**1. Primero comprobamos que tenemos _Java_ instalado en nuestra máquina virtual de _Ubuntu_.**

```
  java -version
```

  <img width="415" height="30" alt="ComprobarJavaUbuntu1" src="https://github.com/user-attachments/assets/e1637adb-b442-43db-aa5b-e1b60463a17c" />
  <img width="636" height="307" alt="ComprobarJavaUbuntu2" src="https://github.com/user-attachments/assets/c4340a95-a217-4a4e-b1ec-142f9d5269f9" />

  Como vemos nos pone que no está instalado en nuestra máquina, entonces instalaremos lo primero de todo _Java_, ya que necesitamos _Java_ para instalar y utilizar _Tomcat_.

**2. Lo actualizamos, para empezar a instalar _Java_.**

```
  sudo apt update
```

  <img width="447" height="41" alt="ComprobarJavaUbuntu3" src="https://github.com/user-attachments/assets/c78ab3a5-18dd-4e96-8a54-bd1465622210" />
  <img width="632" height="565" alt="ComprobarJavaUbuntu4" src="https://github.com/user-attachments/assets/ba6a8f85-cf69-42b7-94e2-4e9d6fe88f39" />

**3. Una vez actualizado todo, instalamos _Java_.**

```
  sudo apt install default-jdk -y
```

  <img width="600" height="37" alt="ComprobarJavaUbuntu5" src="https://github.com/user-attachments/assets/431c29a5-f8a0-4e81-b689-075ba08b0ddb" />
  <img width="924" height="186" alt="ComprobarJavaUbuntu6" src="https://github.com/user-attachments/assets/6d366162-ec53-41e6-83b4-abb588ac59ce" />

  Y comprobamos, que ya definitivamente tenemos isntalado _Java_.

```
  java -version
```  

  <img width="913" height="91" alt="ComprobarJavaUbuntu8" src="https://github.com/user-attachments/assets/b3b0ed26-d289-4b98-9500-6c6fdb50b7c3" />
  <img width="415" height="44" alt="ComprobarJavaUbuntu7" src="https://github.com/user-attachments/assets/94fa3541-f3fc-4266-ad3a-a86af57d1342" />

**4. Ahora actualizaremos el sistema nuevamente, para seguidamente instalar ya el _Tomcat_.**

```
  sudo apt update
```

  <img width="915" height="375" alt="ComprobarJavaUbuntu10" src="https://github.com/user-attachments/assets/0cc93f2d-625d-4fbd-82d3-4b837156510f" />
  <img width="476" height="43" alt="ComprobarJavaUbuntu9" src="https://github.com/user-attachments/assets/e7d6d498-c387-4844-8699-9ee4f6acb2d5" />

```
  sudo apt install tomcat10 tomcat10-admin -y
```

  <img width="1212" height="648" alt="ComprobarJavaUbuntu12" src="https://github.com/user-attachments/assets/7c6c0670-fefd-419e-a692-e5ce723fbea9" />
  <img width="748" height="33" alt="ComprobarJavaUbuntu11" src="https://github.com/user-attachments/assets/cf6d32c5-62ea-4778-806d-3c7b838a82d8" />

**5. Comprobaremos ahora el estado del _Tomcat_.**

```
sudo systemctl status tomcat10
```
  
  <img width="605" height="25" alt="ComprobarJavaUbuntu13" src="https://github.com/user-attachments/assets/314f7fb0-9a6a-4b1a-a844-83bd766e9816" />
  <img width="1210" height="529" alt="ComprobarJavaUbuntu14" src="https://github.com/user-attachments/assets/fc666e79-ca14-4a03-b7bd-271651936e3d" />

  Y comprobamos que funcione del todo nuestro servidor _Tomcat_.

```
http://localhost:8080
```

  <img width="1205" height="446" alt="ComprobarJavaUbuntu15" src="https://github.com/user-attachments/assets/a0ae3c87-3225-46e8-a513-be87704b074c" />
  <img width="1197" height="592" alt="ComprobarJavaUbuntu16" src="https://github.com/user-attachments/assets/c9949810-ff54-47ff-8a88-2e81f0f31540" />


##Investiga y describe brevemente los siguientes elementos de Tomcat:

* **Catalina**

  Catalina es el contenedor de _servlets_ (motor principal) de _Apache Tomcat_. Ejecuta aplicaciones web basadas en _Java_ implementando las especificaciones de _Servlet y Pages_ (Java EE / Jakarta EE).

  * Para comprobar y ver Catalina en nuestra máquina virtual.
      ```
        ls -lt /usr/share/tomcat10/lib/catalina.jar
      ```
      <img width="722" height="34" alt="CatalinaTomcat1" src="https://github.com/user-attachments/assets/e622a053-3017-4f68-b300-8e61b0328d2b" />
      <img width="1132" height="47" alt="CatalinaTomCat2" src="https://github.com/user-attachments/assets/2b13fceb-7dbf-431c-b62e-6ada69480a37" />

      ```
        sudo grep -nE '<Server|<Service|<Engine|<Host|<Context' etc/tomcat10/server.xml
      ```
      
      <img width="1062" height="31" alt="CatalinaTomCat3" src="https://github.com/user-attachments/assets/34ea79ed-4242-4838-bb3b-0e7452e3dac8" />
      <img width="743" height="133" alt="CatalinaTomCat4" src="https://github.com/user-attachments/assets/e199a861-5dd3-4a10-9d51-cfd2ba9e2415" />


* **Coyote**

  Coyote es el componente conector de _Apache Tomcat_ que gestiona las conexiones de red entrantes y salientes, traduciendo los protocolos de red para que el contenedor de _servlets_ (_Catalina_) pueda procesar las peticiones.

  * Para comprobar y ver Coyote en nuestra máquina virtual.

    ```
      ls -lh /usr/share/tomcat10/lib/tomcat-coyote.jar
    ```
    <img width="1181" height="51" alt="CoyoteTomCat1" src="https://github.com/user-attachments/assets/ad7ff467-5478-4818-badf-8793fc4ca12f" />

    ```
      sudo grep -n Connector /etc/tomcat10/server.xml
    ```
    <img width="754" height="35" alt="CoyoteTomCat2" src="https://github.com/user-attachments/assets/afd992e3-9d8c-4d92-921a-234188964846" />
    <img width="868" height="306" alt="CoyoteTomCat3" src="https://github.com/user-attachments/assets/85dafd29-3a53-44eb-92ba-4092159e767e" />

    ```
      sudo ss -ltnp | grep 8080
    ```
    <img width="527" height="34" alt="CoyoteTomCat4" src="https://github.com/user-attachments/assets/a954800e-cb7d-495e-8b12-b4b26d372f4e" />
    <img width="993" height="61" alt="CoyoteTomCat5" src="https://github.com/user-attachments/assets/27ae9a92-2794-4a52-8a5a-a738adf34b3b" />


* **Jasper**

  Jasper es el motor _JSP (JavaServer Pages)_ integrado en _Apache Tomcat_ que convierte las páginas _JSP_ en _servlets_ de _Java_ para que el contenedor pueda ejecutarlas.

   * Para comprobar y ver _Jasper_ en nuestra máquina virtual.

     ```
       ls -lh /usr/share/tomcat10/lib/jasper.jar
     ```
     <img width="691" height="43" alt="JasperTomCat1" src="https://github.com/user-attachments/assets/90a755b8-a9c0-4e00-80ab-e1289f513982" />
     <img width="1100" height="52" alt="JasperTomCat2" src="https://github.com/user-attachments/assets/9b759036-55bb-4556-a16e-c243885d4296" />

     ```
       ls /usr/share/tomcat10/lib | grep -E 'jasper|ecj'
     ```
     <img width="756" height="66" alt="JasperTomcat3ç" src="https://github.com/user-attachments/assets/bf9b8144-3b9d-4b07-9a8f-f8a04ce85bca" />

     ```
       sudo mkdir -p /var/lib/tomcat10/webapps/prueba-jsp
     ```
     <img width="835" height="27" alt="JasperTomcat5" src="https://github.com/user-attachments/assets/640c6bd4-ccbd-459c-abba-f567b806a6b8" />
     <img width="789" height="52" alt="JasperTomcat7" src="https://github.com/user-attachments/assets/c5916253-7a3b-4267-bcfe-6a14863734d1" />

     ```
       sudo nano -p /var/lib/tomcat10/webapps/prueba-jsp/index.jsp
     ```
     <img width="871" height="51" alt="JasperTomcat3" src="https://github.com/user-attachments/assets/55ec10de-9589-4afe-871b-cc975cd707f2" />
     <img width="1034" height="363" alt="JasperTomcat4" src="https://github.com/user-attachments/assets/1f4d3b6c-d3ff-4e89-9e74-5f622f0c038d" />

     ```
       sudo systemctl restart tomcat10
     ```
     <img width="606" height="35" alt="JasperTomcat6" src="https://github.com/user-attachments/assets/86c4fdc5-1b2e-4c2c-87c7-de7b83cc9ab6" />
     <img width="605" height="295" alt="JasperTomcat8" src="https://github.com/user-attachments/assets/00a3ffa2-3db3-4b0a-aa0f-70ffe7580361" />


* **Manager y Host Manager**
  
  En _Apache Tomcat_, Manager (_/manager_) gestiona las aplicaciones web desplegadas en el servidor y Host Manager (_/host-manager_) administra los virtual hosts (dominios o entornos virtuales).

   * Para comprobar y ver _Manager y Host Manager_ en nuestra máquina virtual.

     ```
       ls -l /var/lib/tomcat10/webapps
     ```
      <img width="604" height="45" alt="ManagerHostManager1" src="https://github.com/user-attachments/assets/4c357266-dad7-4b91-a34b-0166b3d11fef" />
      <img width="564" height="140" alt="ManagerHostManager2" src="https://github.com/user-attachments/assets/b49585bd-a8d6-467d-9280-429321464e83" />


* **Estructura básica de directorios (bin, conf, webapps, lib, logs)**

  La estructura básica de directorios de Apache Tomcat separa los ejecutables, la configuración, las librerías, los registros y las aplicaciones desplegadas:
  
  * **bin/**: contiene los scripts y binarios para iniciar, detener y administrar el servidor (por ejemplo, _startup.sh / startup.bat, shutdown.sh / shutdown.bat y catalina.sh / catalina.bat_).
    
  * **conf/**: almacena los archivos de configuración global en formato XML, como server.xml (puertos, conectores y estructura del servidor), _web.xml_ (configuración base de aplicaciones web) y _tomcat-users.xml_ (usuarios y roles).
    
  * **webapps/**: es el directorio por defecto donde se colocan y despliegan las aplicaciones web (carpetas de proyecto o archivos .war) para que Tomcat las sirva automáticamente.
    
  * **lib/**: guarda los archivos _.jar_ compartidos por el propio servidor Tomcat y por todas las aplicaciones web desplegadas en él (como _drivers JDBC_ o librerías comunes).
    
  * **logs/**: registra los archivos de salida y diagnóstico del servidor y de las aplicaciones (como _catalina.out_, _localhost_ y registros de acceso o errores).



  * Para comprobar y ver _Estructura básica de directorios (bin, conf, webapps, lib, logs)_ en nuestra máquina virtual.

    ```
      ls -ld /usr/share/tomcat10/bin
    ```
      <img width="589" height="43" alt="EstructuraBasicaDirectorios1" src="https://github.com/user-attachments/assets/75bc604b-0aee-435a-8da5-7e6327883e02" />
      <img width="662" height="42" alt="EstructuraBasicaDirectorios2" src="https://github.com/user-attachments/assets/5aa82b25-5ae0-4548-bf2a-eed60ebe82cc" />

    ```
      ls -ld /etc/tomct10/
    ```
      <img width="489" height="35" alt="EstructuraBasicaDirectorios3" src="https://github.com/user-attachments/assets/092c69e2-fb45-41a3-917d-b67cbd914334" />
      <img width="590" height="46" alt="EstructuraBasicaDirectorios4" src="https://github.com/user-attachments/assets/613e1d5b-1574-40a7-9618-ca9476a28e0c" />

    ```
      ls -ls /var/lib/tomcat10/webapps
    ```
      <img width="576" height="90" alt="EstructuraBasicaDirectorios5" src="https://github.com/user-attachments/assets/51d2087d-f052-42fa-a02f-c1daf7685de8" />

    ```
      ls -ld /usr/share/tomcat10/lib
    ```
      <img width="704" height="52" alt="EstructuraBasicaDirectorios6" src="https://github.com/user-attachments/assets/d9978f4a-a92f-432f-b519-a7922fe3e525" />

    ```
      ls -ls /var/log/tomcat10
    ```
      <img width="587" height="47" alt="EstructuraBasicaDirectorios7" src="https://github.com/user-attachments/assets/5e7e3a78-0322-417d-ba6f-a5f321a2ba76" />
      
    ```
      ls /etc/tomcat10
    ```
      <img width="918" height="66" alt="EstructuraBasicaDirectorios8" src="https://github.com/user-attachments/assets/39640f2a-2e11-4159-901d-7b2c88db9752" />

      
    ```
      ls /var/lib/tomcat10/webapps
    ```
      <img width="586" height="47" alt="EstructuraBasicaDirectorios9" src="https://github.com/user-attachments/assets/5358877b-83c9-4ed1-b03c-18d6c838da53" />
      

    ```
      ls /usr/share/tomcat10/lib | head -20
    ```
      <img width="647" height="461" alt="EstructuraBasicaDirectorios10" src="https://github.com/user-attachments/assets/de37e1fa-69f0-4736-a0a3-816cb8ffc870" />


    ```
      sudo ls -lh /var/log/tomcat10
    ```
      <img width="573" height="30" alt="EstructuraBasicaDirectorios11" src="https://github.com/user-attachments/assets/e655ff33-e7db-4e94-bf11-3381891de8b7" />
      <img width="776" height="112" alt="EstructuraBasicaDirectorios12" src="https://github.com/user-attachments/assets/628259c5-1620-4757-bba7-d8e57da13ab2" />


* **Flujo interno de funcionamiento: recepción de peticiones, contenedores, despliegue de aplicaciones**

  El funcionamiento interno de _Apache Tomcat_ se basa en una arquitectura jerárquica de componentes anidados (definidos en _server.xml_) que procesan las peticiones _HTTP_ y gestionan el ciclo de vida de las aplicaciones web _Java_.

  ```
    sudo grep -nE '<Server|<Servicio|<Engine|<Host|<Context|<Connector' /etc/tomcat10/server.xml
  ```
    <img width="1168" height="36" alt="FlujoInternoFuncionamiento1" src="https://github.com/user-attachments/assets/ce1d88c6-6d28-4f8b-831e-bb889b8b4ed2" />
    <img width="1181" height="222" alt="FlujoInternoFuncionamiento2" src="https://github.com/user-attachments/assets/3342eff9-96f8-42bb-aca8-5937a7f6824c" />

  ```
    curl -I http://localhost:8080/prueba-jsp/
  ```
    <img width="665" height="35" alt="FlujoInternoFuncionamiento3" src="https://github.com/user-attachments/assets/9c99f8e2-a2a9-45cd-bec2-f06f2bc688dd" />

  ```
    sudo tail -20 /var/log/tomcat10/catalina.out
  ```
    <img width="716" height="50" alt="FlujoInternoFuncionamiento4" src="https://github.com/user-attachments/assets/7cff8ab9-6ac5-4260-a415-3cb98c6f22da" />
    <img width="1203" height="647" alt="FlujoInternoFuncionamiento5" src="https://github.com/user-attachments/assets/dec0c2b7-eaf2-439e-9743-24332a6e81ce" />

    ```
      sudo ls -lt /var/log/tomcat10
    ```
    <img width="544" height="26" alt="FlujoInternoFuncionamiento6" src="https://github.com/user-attachments/assets/fdf487e5-6aa8-4cfb-8b83-d22eccd31b8b" />

    ```
      sudo journalctl -u tomcat10 -n 20 --no-pager
    ``` 
    <img width="713" height="28" alt="FlujoInternofuncionamiento7" src="https://github.com/user-attachments/assets/ed435a98-924f-49c8-99f7-c8f9fdf77aa2" />
    <img width="1203" height="657" alt="FlujoInternoFuncionamiento8" src="https://github.com/user-attachments/assets/4973ed46-69f3-4586-84cf-4a93fd047514" />


## **Resumen Final**
_Escribe un resumen de 5–10 líneas explicando para qué sirve cada componente y dónde se ubica en el sistema._

Apache Tomcat está formado por diferentes componentes que trabajan juntos para ejecutar aplicaciones web Java.

* **Catalina**: es el contenedor principal que gestiona las aplicaciones web y se encuentra en _/usr/share/tomcat10/lib/catalina.jar_.

* **Coyote**: recibe las peticiones HTTP de los navegadores y se encuentra en _/usr/share/tomcat10/lib/tomcat-coyote.jar_.

* **Jasper**: procesa las páginas JSP y se encuentra en _/usr/share/tomcat10/lib/jasper.jar_.

* **Manager y Host Manager**: permiten administrar las aplicaciones y los hosts virtuales, y se encuentran disponibles dentro de las aplicaciones web de Tomcat.

* **bin**: contiene los ejecutables y scripts del servidor.

* **conf**: almacena los archivos de configuración, como _server.xml_, en _/etc/tomcat10_.

* **webapps**: contiene las aplicaciones web en _/var/lib/tomcat10/webapps_.

* **lib**: almacena las bibliotecas Java en _/usr/share/tomcat10/lib_.

* **logs**: guarda los registros y errores del servidor en _/var/log/tomcat10_.

El funcionamiento comienza cuando Coyote recibe una petición, Catalina la gestiona mediante sus contenedores y la aplicación correspondiente la procesa para devolver una respuesta al navegador.



    




  
  

      










 
     

  



     



     

     

     
     


    

    


    
    


    
    
  

      


      


  



  




 






