### REQUERIMIENTO
V!ktzAxAsR6aZHFXhKVT

**Hola Joel, se requiere habilitar en el CD Santa Anita un nuevo SSID FAPE_COLABORADORES para la conexión de usuarios que pertenecen a todos los dominios, posterior a la migración debe desaparecer el QS_Colaboradores, por tal motivo el día de hoy tendremos una reunión a horas 3:00 p.m. para realizar las coordinaciones y medir los tiempos de las labores por la ventana horaria que brindó la operación para el día 25/05 5:00 a.m.**

* Para realizar una configuracion en el controlador se tiene que dirigir en la carpeta quimica_suiza(2) desde hay se hace las configuraciones
  * dependera si queremos agregar o eliminar un SSID

![image](https://github.com/user-attachments/assets/e5b794a3-e590-40c7-959a-74ebe98f766c)


* Desde el controlador se puede observar que el ssid QS_Colaboradores esta en la vlan 27 con segmento 172.18.14.0/24 y en el core tambien se observa
el segmento de la vlan 27

![image](https://github.com/user-attachments/assets/871e50d4-b9bd-4672-a5c0-01bbda6d1fe1)

![image](https://github.com/user-attachments/assets/169b4187-5103-4f55-bd45-bb9e739c3fec)


* El segmento de red que aprenden sus clientes para el ssid QS_Colaboradores es como muestra la imagen

![image](https://github.com/user-attachments/assets/256e1971-9aae-4fb4-b0d9-ac4cd1994cdf)


* Esta es la configuracion que actualmente tiene el ssid QS_Colaboradores,para la sede santa anita el ssid QS_Colaboradores es el unico que tiene en la parte security modo enterprise Auth servers:Radius_WIN

![image](https://github.com/user-attachments/assets/0bc0f551-76ce-46a6-9171-850c36b7286d)

![image](https://github.com/user-attachments/assets/b68a2079-a840-4154-ba48-e5bd08f9b8d7)

![image](https://github.com/user-attachments/assets/18188aee-794c-49b7-bd54-f4ba2e3fd099)

![image](https://github.com/user-attachments/assets/86c1090a-6a6c-4eda-a891-9d441fcc686f)

![image](https://github.com/user-attachments/assets/e2d450f5-7a71-41cb-a8eb-b032a66d9c84)


### * Agregar nuevo servidor radius
***
**1. Vaya a Configuración>Autenticación>Servidores de autenticación**
    link [agregar nuevo servidor radius](https://www.opswat.com/docs/manac/knowledge-base/how-do-i-send-radius-accounting-to-nac-for-aruba-mobi)










* Consultas a realizar en la reunion
     * 

* iNDICE
https://community.arubanetworks.com/discussion/C-8x-how-to-create-a-wlan-from-scratch
