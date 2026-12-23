# **Tomcat: Configuración de seguridad en Tomcat**

## **Comprobar que Tomcat está instalado y funcionando.**

Primero comprbamos que Tomcat está instalado y que funciona, y como hemos hecho ya ejercicios con tomcat solo es comprobación por si tenenmos algún problema o error.

```
  sudo systemctl status tomcat10
```
<img width="1213" height="593" alt="comprobarTomcatInstalado1" src="https://github.com/user-attachments/assets/0cc33eb5-2d5a-4460-8bb3-ffe31436b689" />

```
  dpkg -l | grep tomcat10
```
<img width="1210" height="258" alt="comprobarTomcatInstalado2" src="https://github.com/user-attachments/assets/5eb63a6f-6f5f-42b8-96a5-db63d27803f6" />


## **Instalar el panel Manager**

Instale el Panel mnanager que es necesario para el panel de administración de tomcat.

```
  sudo apt install tomcat10-admin -y
```
<img width="728" height="63" alt="instalarPanelManager1" src="https://github.com/user-attachments/assets/85cb56db-784b-461c-83ac-fd996994bc65" />
<img width="839" height="172" alt="instalarPanelManager2" src="https://github.com/user-attachments/assets/5b6adea2-45e9-4043-bc2f-75b8617dae3c" />


## **Definir roles y usuarios en tomcat-users.xml.**

PAra asignar roles y usuarios, lo que tuve que hacer es con el siguiente comando abri el archivo de configuración y cree un usuario y asigné un rol mediando lo del panel de administracion que instalamos.

```
  sudo nano /etc/tomcat10/tomcat-users.xml
```
<img width="694" height="43" alt="CrearUsuariosYRoles1" src="https://github.com/user-attachments/assets/18ee912f-6732-479e-9b00-2da4188edde2" />
<img width="1201" height="827" alt="CrearUsuariosYRoles2" src="https://github.com/user-attachments/assets/8bac38df-9cbc-4983-a6c8-c602411a4944" />


## **Reiniciar Tomcat para aplicar los cambios.**

Para aplicar los cambios que hicimos en el archivo de configuración, es necesario cnfigurar tomcat, asi que eso hacemos.

```
  sudo systemctl restart tomcat10

  sudo systemctl status tomcat10
```
<img width="561" height="67" alt="reiniciarParaCambios1" src="https://github.com/user-attachments/assets/4a509b51-7a73-4234-91b0-f4a6c4ebbf01" />
<img width="1206" height="537" alt="reiniciarParaCambios2" src="https://github.com/user-attachments/assets/7c1501bd-b1e4-47b9-a49b-bc73bc5b7359" />


## **Comprobar el acceso autenticado.**

Lo iba a comprobar cómo siempre en el firefox de mi máquina virtual, pero me esta dando problemas el firefox de la máquina virtual en el ordenador de mi casa, así que lo comprobaré de otra manera.

Primero lo comprobé sin credenciales, mediante este comando, y si salía 401, es que funciona perfectamente.

```
  curl -I http://localhost:8080/manager/html
```
<img width="818" height="243" alt="comprobarWeb" src="https://github.com/user-attachments/assets/ec6db3a9-6281-4046-9ae1-9c0dce88946d" />


Vale y ahora la comprobaré con credenciales, que es con la contraseña que pusimos cuando hicimos el usuario en el archivo de configuración, mediante este comando.

```
  curl -I -u admin http://localhost:8080/manager/html
```
<img width="772" height="236" alt="comprobarWeb2" src="https://github.com/user-attachments/assets/89330686-7112-4f9a-9c38-7659b4ab453d" />







