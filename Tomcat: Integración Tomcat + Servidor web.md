# **Tomcat: Integración Tomcat + Servidor web**

## **Instala Apache en tu máquina virtual, si no está ya instalado.**

Yo ya tenía instalado _Apache_, y para comprobarlo utilicé este comando

```
  apache2 -version
```
  <img width="506" height="115" alt="Apache1" src="https://github.com/user-attachments/assets/c9a46659-a3e4-4bc9-b235-b20e2328435e" />

Y este para comprobar que _Apache_ efectivamente esta funcionando

```
  sudo systemctl status apache2
```
<img width="682" height="454" alt="apache2" src="https://github.com/user-attachments/assets/da89c166-624e-4d0c-8d8b-4fe3f49d79b4" />


## **Configura un conector AJP o un reverse proxy hacia Tomcat.**

Ahora vamos a empezar a activar los módulos necesarios para que nos funcione lo de _Reverse Proxy_.

Estos dos comandos nos van a hacer que _Apache_ se conecte a _Tomcat_

```
  sudo a2enmod proxy
```
<img width="571" height="117" alt="activarModulosParaReserveProxy1" src="https://github.com/user-attachments/assets/f6439bd3-6990-441f-9caf-623a1c896257" />
<img width="626" height="133" alt="activarModulosParaReserveProxy2" src="https://github.com/user-attachments/assets/eb8c5fae-dc50-48df-b27d-ff8d59bc8846" />


Ahora crearemos un archivo de configuración para conectar _Apache_ y _Tomcat_.

```
  sudo nano /etc/apache2/sites-available/tomcat-proxy.conf
```

<img width="918" height="65" alt="configReserveProxy1" src="https://github.com/user-attachments/assets/cb23ee14-c1b1-41c3-910e-06d0a92f7937" />
<img width="925" height="285" alt="configReserveProxy2" src="https://github.com/user-attachments/assets/20a3aa33-5fea-41f9-ad72-8d5ccd3d4811" />

Con estos dos módulos conseguimos que _Apache_ pueda actuar como intermediario entre el navegador y _Tomcat_.

* **proxy**: permite que _Apache_ funcione como _servidor proxy_.
* **proxy_http**: permite que _Apache_ envíe peticiones _HTTP_ a _Tomcat_.



Y ahora por ultimo, activaremos el archivo que acabamos de crear para activar la configuración puesta en el.

```
  sudo a2ensite tomcat-proxy
```
<img width="673" height="112" alt="activarConfig1" src="https://github.com/user-attachments/assets/f30dc4c6-a55b-466f-b34b-ecabd60f77c0" />

En este archivo configuramos el _Reverse Proxy_ para que _Apache_ redirija las peticiones que recibe de nuestra aplicación hacia _Tomcat_.

Utilizamos **ProxyPass** para enviar las peticiones a _Tomcat_ y **ProxyPassReverse** para gestionar las respuestas que devuelve.


Comprobamos también que la configuración de _Apache_ no tiene errores.

```
  sudo apache2ctl cinfigtest
```
<img width="1291" height="133" alt="activarConfig2" src="https://github.com/user-attachments/assets/422d3a44-b509-4c71-b615-c57ff916f1ae" />

Y por último ya reiniciamos para que se nos ponga todo bien.

```
  sudo systemctl reload apache2
```
<img width="636" height="55" alt="activarConfig3" src="https://github.com/user-attachments/assets/dcbb2fea-54bf-4d3d-b596-49379ba9471f" />

Ya teniendo eso ahora comprobaremos que Apache y Tomcat nos funcionen.

Comprobamos el status, el estado de dcada uno. 



* **_Tomcat_**.
  
  ```
    sudo systemctl status tomcat10
  ```
  <img width="680" height="535" alt="comprobarApacheYTomcat1" src="https://github.com/user-attachments/assets/bd2241b6-f529-46d3-ba2e-9164b9381c5b" />




* **_Apache_**.

  ```
    sudo systemctl status apache2
  ```
  <img width="602" height="462" alt="comprobarApacheYTomcat2" src="https://github.com/user-attachments/assets/2021a553-db69-4943-826f-d70e9dd019f3" />


## **Verifica que la aplicación web responde a través del servidor web.**

Y por último, comprobamos que efectivamente nos funciona nuestra aplicación web.

Como nos pide con _Apache_ lo comprobamos con _Apache_, que en este no hay que poner los puertos _8080_ como en _Tomcat_ que si hay que poner puertos. Usé la que ya había creado para el ejercicio anterior.

```
  http://localhost/mi-aplicacion/
```
<img width="298" height="49" alt="accederAAppWebapache1" src="https://github.com/user-attachments/assets/75b1cf03-f907-444e-b239-85bb7c53e393" />
<img width="1043" height="325" alt="accederAAppWebApache2" src="https://github.com/user-attachments/assets/2427c808-9cc8-4f17-a643-2a38d9c74328" />

Y para comprobar que funciona, tambien lo podemos comprobar desde la terminal, y te te pone el _200_, es que funciona todo correctamente que es un _OK_.

```
  curl -I http://localhost/mi-aplicacion/
```
<img width="898" height="197" alt="accederAAppWebApache3" src="https://github.com/user-attachments/assets/aaed7d97-e5b7-475e-bb80-4a3f1590b21c" />


## **Conclusión**

Con esta práctica hemos conseguido integrar _Apache_ y _Tomcat_ mediante un _Reverse Proxy_.

_Apache_ recibe las peticiones del navegador a través del puerto 80 y las redirige a _Tomcat_, que es el encargado de ejecutar nuestra aplicación web.

Finalmente, hemos comprobado que la aplicación funciona correctamente accediendo a ella mediante _Apache_, sin necesidad de indicar el puerto _8080_.


