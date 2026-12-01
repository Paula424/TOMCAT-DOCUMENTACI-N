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



  




 






