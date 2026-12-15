# **Tomcat: Despliegue simple de una aplicación web**

## **Descarga un archivo WAR de ejemplo.**

Lo primero que hice es crearme una carpeta para guardar ahí todo lo que voy a crear y necesitar para mi página web.

```
  mkdir -p ~/mi-aplicacion/WEB-INF
```
<img width="630" height="48" alt="CrearAppWeb1" src="https://github.com/user-attachments/assets/92bc89a3-4723-4587-afe6-0f8bd81f86dc" />
<img width="616" height="52" alt="CrearAppWeb2" src="https://github.com/user-attachments/assets/36945ac0-2d84-4943-825a-b102ea12894c" />

Y luego hago un _nano_, y lo abro para poner todo lo que quiero que se muestre en mi web, que va a ser obviamente _.jsp_.

```
  nano ~/mi-aplicacion/index.jsp
```
<img width="591" height="40" alt="CrearappWeb3" src="https://github.com/user-attachments/assets/4fdea429-d5bb-4443-980e-95c3a9e503ca" />
<img width="876" height="312" alt="CrearAppWeb4" src="https://github.com/user-attachments/assets/b4e58e79-a0da-473d-8119-1c7dc2d28fc8" />


Ahora vamos a ver el procedimiento de como descargar un archivo _.war_.

Primero creamos un archivo _.war_ a partir del contenido que tengamos en la carpeta llamada **mi-aplicacion**.

```
  cd~
  jar -cvf mi-aplicacion.war -C mi-aplicacion .
```
<img width="790" height="63" alt="War1" src="https://github.com/user-attachments/assets/251cef2e-6336-47df-977f-a9d324983d8d" />
<img width="736" height="115" alt="War2" src="https://github.com/user-attachments/assets/688b414a-1e0c-4ac5-a5a4-d67333bdb71f" />

Y luego comprobamos que efectivamente tenemos descargado y creado nuestro archivo _.war_ en nuestra máquina.

```
  ls -lh ~/mi-aplicacion.war
```
<img width="760" height="68" alt="War3" src="https://github.com/user-attachments/assets/d09c8aa6-0d38-4ecc-b27d-80073889a753" />



## **Despliega el WAR en la carpeta webapps.**

Ahora lo que haremos es copiar el archivo _.war_ a la carpeta **webapps** para que funcione en Tomcat la aplicación.

```
  sudo cp ~/mi-aplicacion.war /var/lib/tomcat10/webapps/
```
<img width="792" height="47" alt="WarTomcat1" src="https://github.com/user-attachments/assets/34aa247d-b8c6-4afd-98fd-93f64e035e4d" />
<img width="902" height="68" alt="WarTomcat2" src="https://github.com/user-attachments/assets/65105ead-a779-4cd9-991b-e273fdbabcff" />


Y ahora comprobamos que se ha copiado nuestro archivo _.war_ en neustra carpeta **webapps**.

```
  ls -lh /var/lib/tomcat10/webapps/
```
<img width="637" height="159" alt="WarTomcat3" src="https://github.com/user-attachments/assets/85b0b571-81c7-4e9e-bcc7-23eff680d6fc" />



## **Observa el despliegue automático y describe los pasos que realiza Tomcat internamente.**

Una vez que hemos copiado nuestro archivo _.war_ en la carpeta **webapps**, Tomcat detecta automáticamente que hay una nueva aplicación que desplegar.

El procedimiento que realiza internamente es el siguiente:

1. **Detecta el archivo WAR:** Tomcat comprueba que hay un nuevo archivo dentro de la carpeta **webapps**.

2. **Descomprime el archivo:** Tomcat extrae automáticamente el contenido del _.war_ y crea una carpeta con el mismo nombre (**mi-aplicacion**).

3. **Prepara la aplicación:** Lee la estructura de archivos y busca los recursos y configuraciones necesarios para ejecutar la aplicación.

4. **Prepara las páginas JSP:** Cuando accedemos a nuestra página _.jsp_ por primera vez, Tomcat utiliza Jasper para traducirla a código Java y compilarla.

5. **Despliega la aplicación:** Finalmente, la aplicación queda disponible para acceder desde el navegador.

Todo este proceso se realiza automáticamente gracias a Tomcat, sin necesidad de descomprimir manualmente el archivo ni configurar la aplicación desde cero.


## **Accede a la aplicación.**

Y por ultimo para mostrar nuestra aplicación, y comprobar que efectivamente está todod bien, haremos lo siguiente, primero nos metemos al navegador y ponemos etso:

```
  http://localhost:8080/mi-aplicacion/
```
<img width="620" height="150" alt="App1" src="https://github.com/user-attachments/assets/556ccec1-95a6-48c9-a8f3-9368297e07a0" />

Y efectivamnete nos funciona.

<img width="1079" height="286" alt="App2" src="https://github.com/user-attachments/assets/8207bf66-15e9-4f0c-85c7-ba23662ad776" />


  
  
