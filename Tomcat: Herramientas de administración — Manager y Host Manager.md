# **Tomcat: Herramientas de administración — Manager y Host Manager**

## **Introducción**

En esta práctica vamos a trabajar con las herramientas de administración de Apache Tomcat: Tomcat Manager y Tomcat Host Manager.

El objetivo es conocer sus funciones principales y aprender a gestionar aplicaciones web y hosts virtuales desde el servidor.

Como el navegador Firefox de la máquina virtual funcionaba muy lento y se me congelaba y tal, he realizado las comprobaciones y operaciones mediante comandos desde la terminal utilizando curl.

## **Configuración inicial de Tomcat**

### **Configuración del usuario administrador**

Primero he accedido al archivo de configuración de usuarios de Tomcat

```
  sudo nano /etc/tomcat10/tomcat-users.xml
```
<img width="764" height="72" alt="configAccesoManagerYHostManager1" src="https://github.com/user-attachments/assets/162135de-dfbf-41a9-a3af-1cb808f337a8" />
<img width="940" height="692" alt="configAccesoManagerYHostManager2" src="https://github.com/user-attachments/assets/72faf6df-076c-4b66-8056-30a067fea57a" />


En este archivo he configurado los roles necesarios para poder acceder a las herramientas de administración.

Los roles utilizados han sido:

* **manager-gui:** permite acceder a Tomcat Manager.

* **admin-gui:** permite acceder a Tomcat Host Manager.

* **manager-script:** permite administrar aplicaciones mediante comandos.

* **admin-script:** permite administrar hosts virtuales mediante comandos.


### **Reinicio del servidor**

Después de guardar los cambios, he reiniciado Tomcat

```
  sudo systemctl restart tomcat10
```
<img width="605" height="57" alt="configAccesoManagerYHostManager3" src="https://github.com/user-attachments/assets/57a51364-8d29-45ce-a290-7d606a9a245a" />


## **Tomcat Manager**

### **Acceso a Tomcat Manager**

Tomcat Manager es una herramienta que permite administrar las aplicaciones web desplegadas en el servidor.

Su dirección de acceso es:

_http://localhost:8080/manager/html_

Para comprobar que tenía acceso

```
  curl -s -o /dev/null -w "%{http_code}\n" -u admin http://localhost:8080/manager/html
```

<img width="960" height="116" alt="accederTomcatManager6" src="https://github.com/user-attachments/assets/0635b327-7066-4fd5-b468-7cf9e1d3d736" />

El resultado obtenido ha sido 200, lo que indica que el acceso se ha realizado correctamente.


### **Consulta de aplicaciones desplegadas**

Para consultar las aplicaciones que estaban instaladas en Tomcat he utilizado

```
  curl -u admin http://localhost:8080/manager/text/list
```

<img width="899" height="65" alt="Captura de pantalla 2026-12-29 135734" src="https://github.com/user-attachments/assets/6d8251f8-b064-4bc7-95cc-00e2b5b2c7bd" />
<img width="785" height="143" alt="Captura de pantalla 2026-12-29 135843" src="https://github.com/user-attachments/assets/f85d69b6-1644-4c3d-914c-3ed072c363dd" />

Este comando muestra las aplicaciones desplegadas y su estado.


### **Parada de una aplicación (Stop)**

He detenido la aplicación prueba-jsp

```
  curl -u admin "http://localhost:8080/manager/text/stop?path=/prueba-jsp"
```
<img width="947" height="87" alt="Captura de pantalla 2026-12-29 142014" src="https://github.com/user-attachments/assets/48243248-4c26-410b-9372-029ebceddd9f" />

Esta operación permite detener temporalmente una aplicación sin eliminarla del servidor.


### **Inicio de una aplicación (Start)**

Después he vuelto a iniciar la aplicación

```
  curl -u admin "http://localhost:8080/manager/text/start?path=/prueba-jsp"
```
<img width="945" height="109" alt="Captura de pantalla 2026-12-29 161926" src="https://github.com/user-attachments/assets/1302a24a-a9b5-4fe8-a83b-a2ef1ea257fc" />

Esta función permite poner en funcionamiento una aplicación que estaba detenida.


### **Recarga de una aplicación (Reload)**

Para recargar la aplicación he utilizado

```
  curl -u admin "http://localhost:8080/manager/text/reload?path=/prueba-jsp"
```
<img width="949" height="93" alt="Captura de pantalla 2026-12-29 162224" src="https://github.com/user-attachments/assets/fd78092d-8606-4f9a-a076-e01c049e64ab" />

La recarga permite volver a cargar una aplicación desplegada en Tomcat.


### **Despliegue de una aplicación (Deploy)**

Para realizar esta prueba he utilizado una aplicación web empaquetada en un archivo WAR llamado mi-aplicacion.war, que ya estaba disponible en el directorio de aplicaciones de Tomcat.

```
  ls -lh /var/lib/tomcat10/webapps/
```
<img width="755" height="154" alt="Captura de pantalla 2026-12-29 162559" src="https://github.com/user-attachments/assets/8fdbb43d-2f2f-4fc7-89da-cb1f1335b8e9" />

```
  ls -lh /var/lib/tomcat10/webapps/*.war
```
<img width="917" height="48" alt="Captura de pantalla 2026-12-29 163355" src="https://github.com/user-attachments/assets/ee0813c2-29a9-4699-838a-ac1913a0995a" />

```
  curl -u admin --upload-file /var/lib/tomcat10/webapps/mi-aplicacion.war "http://localhost:8080/manager/text/deploy?path=/mi-aplicacion&update=true"
```
<img width="947" height="89" alt="Captura de pantalla 2026-12-29 164706" src="https://github.com/user-attachments/assets/14cc8b9b-2e53-4b10-b6e5-db8f871ff82f" />

Esta operación permite instalar una aplicación web en Tomcat mediante un archivo WAR.


## **Tomcat Host Manager**

### **Acceso a Host Manager**

Tomcat Host Manager es una herramienta que permite administrar los hosts virtuales de Apache Tomcat.

Su dirección de acceso es:

_http://localhost:8080/host-manager/html_

Para comprobar el acceso he utilizado

```
  curl -s -o /dev/null -w "%{http_code}\n" -u admin http://localhost:8080/host-manager/html
```
<img width="960" height="116" alt="Captura de pantalla 2026-12-28 185848" src="https://github.com/user-attachments/assets/65698e0c-61ca-4c7b-87a6-40238b07a6cd" />

El resultado obtenido ha sido 200, indicando que el acceso funciona correctamente.


### **Consulta de hosts virtuales**

Para consultar los hosts existentes he utilizado

```
  curl -4 -u admin http://127.0.0.1:8080/host-manager/text/list
```
<img width="1020" height="120" alt="Captura de pantalla 2026-12-29 211022" src="https://github.com/user-attachments/assets/79acb40e-c914-4ea3-bc64-2829f3494708" />

Este comando muestra los hosts virtuales configurados en Tomcat.


### **Creación de un host virtual**

A continuación he creado un nuevo host virtual llamado _prueba.local_.

Primero he preparado su directorio

```
  sudo mkdir -p /var/lib/tomcat10/host-prueba
```
<img width="704" height="74" alt="Captura de pantalla 2026-12-29 211632" src="https://github.com/user-attachments/assets/c16417ad-a70f-4767-bb29-a25a6bba266d" />

Después he asignado los permisos correspondientes

```
  sudo chown -R tomcat:tomcat /var/lib/tomcat10/host-prueba
  sudo chmod 755 /var/lib/tomcat10/host-prueba
```
<img width="827" height="75" alt="Captura de pantalla 2026-12-29 211722" src="https://github.com/user-attachments/assets/2ffb46ee-f844-4bbe-a04c-0a775e7c580f" />
<img width="703" height="67" alt="Captura de pantalla 2026-12-29 211820" src="https://github.com/user-attachments/assets/e69c37fb-0ac7-4dc5-b0f7-db8af936906a" />

Por último, he utilizado el siguiente comando para crear el host

```
  curl -4 -u admin "http://127.0.0.1:8080/host-manager/text/add?name=prueba.local&appBase=host-prueba&autoDeploy=true&deployOnStartup=true&unpackWARs=true"
```
<img width="1212" height="99" alt="Captura de pantalla 2026-12-29 211559" src="https://github.com/user-attachments/assets/21c405b3-13f9-40ff-9120-f762ec25a3ca" />

Esta operación crea un nuevo host virtual con el nombre prueba.local y configura su directorio de aplicaciones.


### **Comprobación del nuevo host**

Para comprobar que se había creado correctamente, he vuelto a consultar la lista

```
  curl -4 -u admin http://127.0.0.1:8080/host-manager/text/list
```
<img width="867" height="140" alt="Captura de pantalla 2026-12-29 211943" src="https://github.com/user-attachments/assets/aeb4492d-1a09-49ed-826d-6f0f6d15edb9" />

En el resultado aparece el host localhost y el nuevo host _prueba.local_.


## **Fichas descriptivas de las herramientas**

### **Ficha descriptiva: Tomcat Manager**

**Nombre**: Tomcat Manager.

**Descripción**: Herramienta web de administración que permite gestionar las aplicaciones desplegadas en Apache Tomcat.

**Funciones principales**:

* **Deploy**: desplegar nuevas aplicaciones mediante archivos _WAR_.

* **Start**: iniciar aplicaciones detenidas.

* **Stop**: detener aplicaciones en funcionamiento.

* **Reload**: recargar aplicaciones.

* **Undeploy**: eliminar aplicaciones desplegadas.

* **List**: consultar las aplicaciones instaladas.

**Dirección de acceso**: _http://localhost:8080/manager/html_

**Utilidad**: Facilita la administración y el mantenimiento de las aplicaciones web del servidor.


### **Ficha descriptiva: Tomcat Host Manager**

**Nombre**: Tomcat Host Manager.

**Descripción**: Herramienta de administración que permite gestionar los hosts virtuales configurados en Apache Tomcat.

**Funciones principales**:

* Crear nuevos hosts virtuales.

* Consultar los hosts existentes.

* Eliminar hosts virtuales.

* Configurar el directorio de aplicaciones.

* Configurar opciones de despliegue automático.

**Dirección de acceso**: _http://localhost:8080/host-manager/html_

**Utilidad**: Permite administrar diferentes hosts virtuales dentro de un mismo servidor Tomcat.


### **Conclusión**

Con esta práctica he aprendido a utilizar las herramientas Tomcat Manager y Tomcat Host Manager.

He realizado pruebas de despliegue, inicio, parada y recarga de aplicaciones web. También he creado un nuevo host virtual llamado prueba.local.

De esta forma he podido conocer las funciones principales de ambas herramientas y comprobar cómo se administra un servidor Apache Tomcat.






  




