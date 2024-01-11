### Lanzamiento del servicio

* EC2 AWS (instalación del servicio bare metal)
* Ubuntu Server 22.04
* JDK 21

![jdk21](https://github.com/EviLAsRz/IW2023-2024-OMW/blob/main/WikiImg/java21.jpg)
* SGBD PostgreSQL (Necesario para el funcionamiento de las pruebas con Sonarqube)

![postgres](https://github.com/EviLAsRz/IW2023-2024-OMW/blob/main/WikiImg/postgres.jpg)
* Creación de un servicio para lanzar la aplicación como servicio (usando systemd)

![service](https://github.com/EviLAsRz/IW2023-2024-OMW/blob/main/WikiImg/servicio.jpg)
* IP elástica generada para acceder a la aplicación usando la misma dirección pública

### SMTP

* Conexión a servidor SMTP usando Gmail

![smtp](https://github.com/EviLAsRz/IW2023-2024-OMW/blob/main/WikiImg/smtp.jpg)
* Envío de mails a los usuarios de la aplicación

### Sonarqube
![SonarQube1](https://github.com/EviLAsRz/IW2023-2024-OMW/blob/main/WikiImg/sonar1.png)
![SonarQube2](https://github.com/EviLAsRz/IW2023-2024-OMW/blob/main/WikiImg/sonar2.png)
* Implementación de las pruebas de código fuente usando la herramienta Sonarqube
* Se encuentra alojada en un servidor de pruebas