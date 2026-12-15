# **Tomcat: Integración Tomcat + Servidor web**

## **Instala Apache en tu máquina virtual, si no está ya instalado.**

Yo ya tenía instalado Apache, y para comprobarlo utilicé este comando

```
  apache2 -version
```
  <img width="506" height="115" alt="Apache1" src="https://github.com/user-attachments/assets/c9a46659-a3e4-4bc9-b235-b20e2328435e" />

Y este para comprobar que apache efectivamente esta funcionando

```
  sudo systemctl status apache2
```
<img width="682" height="454" alt="apache2" src="https://github.com/user-attachments/assets/da89c166-624e-4d0c-8d8b-4fe3f49d79b4" />


## **Configura un conector AJP o un reverse proxy hacia Tomcat.**

Ahora vamos a empezar a activar los módulos necesarios para que nos funcione lo de Reverse Proxy.

Estos dos comandos nos van a hacer que Apache se conecte a Tomcat

```
  sudo a2enmod proxy
```
<img width="571" height="117" alt="activarModulosParaReserveProxy1" src="https://github.com/user-attachments/assets/f6439bd3-6990-441f-9caf-623a1c896257" />
<img width="626" height="133" alt="activarModulosParaReserveProxy2" src="https://github.com/user-attachments/assets/eb8c5fae-dc50-48df-b27d-ff8d59bc8846" />


Ahora crearemos un archivo de configuración para conectar Apache y Tomcat.

```
  sudo nano /etc/apache2/sites-available/tomcat-proxy.conf
```

<img width="918" height="65" alt="configReserveProxy1" src="https://github.com/user-attachments/assets/cb23ee14-c1b1-41c3-910e-06d0a92f7937" />
<img width="925" height="285" alt="configReserveProxy2" src="https://github.com/user-attachments/assets/20a3aa33-5fea-41f9-ad72-8d5ccd3d4811" />


