# **Tomcat: Despliegue simple de una aplicación web**

## **Descarga un archivo WAR de ejemplo.**

Lo primero que hice es crearme una carpeta para guardar ahí todo lo que vpy a crear y necesitar para mi página web.

```
  mkdir -p ~/mi-aplicacion/WEB-INF
```
<img width="630" height="48" alt="CrearAppWeb1" src="https://github.com/user-attachments/assets/92bc89a3-4723-4587-afe6-0f8bd81f86dc" />
<img width="616" height="52" alt="CrearAppWeb2" src="https://github.com/user-attachments/assets/36945ac0-2d84-4943-825a-b102ea12894c" />

Y luego hago un nano, y lo abro para poner todo lo que quiero que se muestre en mi web, que va a ser obviamente .jsp.

```
  nano ~/mi-aplicacion/index.jsp
```
<img width="591" height="40" alt="CrearappWeb3" src="https://github.com/user-attachments/assets/4fdea429-d5bb-4443-980e-95c3a9e503ca" />
<img width="876" height="312" alt="CrearAppWeb4" src="https://github.com/user-attachments/assets/b4e58e79-a0da-473d-8119-1c7dc2d28fc8" />


Ahora vamos a ver el procedimiento de como descargar un archivo war.

Primero creamos un archivo war a partir del contenido que tengamos en la carpeta llamada mi-aplicacion.

```
  cd~
  jar -cvf mi-aplicacion.war -C mi-aplicacion .
```
<img width="790" height="63" alt="War1" src="https://github.com/user-attachments/assets/251cef2e-6336-47df-977f-a9d324983d8d" />
<img width="736" height="115" alt="War2" src="https://github.com/user-attachments/assets/688b414a-1e0c-4ac5-a5a4-d67333bdb71f" />

Y luego comprobamos que efectivamente tenemos descargado y creado nuestro archivo .war en nuestra máquina.

```
  ls -lh ~/mi-aplicacion.war
```
<img width="760" height="68" alt="War3" src="https://github.com/user-attachments/assets/d09c8aa6-0d38-4ecc-b27d-80073889a753" />



## **Despliega el WAR en la carpeta webapps.**


  
