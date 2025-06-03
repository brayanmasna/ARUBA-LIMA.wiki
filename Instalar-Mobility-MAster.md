# El paso a paso de instalar 

1. Descargar el firmware desde el portal de Aruba

![image](https://github.com/user-attachments/assets/00b11951-0929-4d72-bed9-9d2da350a3ac)

2. Debe ser en formato OVA,por que vamos a instalar desde cero en el VMware.

![image](https://github.com/user-attachments/assets/908a374a-d732-49d5-b653-640136b38fd2)

3. Instalamos en nuestra maquina virtual File -> Open

![image](https://github.com/user-attachments/assets/0acffaf7-ec76-4a9e-b394-c70d25337924)

4. Luego solito cargar el sistema y esperamos

![image](https://github.com/user-attachments/assets/3a9c2eb4-cbd3-4a82-9151-8a11100775be)

5. Ahora nos pedira datos para completar: seguir los pasos de la imagen con su direccion ip 10.10.10.1/24 10.10.10.2 
      * El usuario es **admin**
      * El password es **Aruba123**
      
![image](https://github.com/user-attachments/assets/2031ee04-cac5-4b52-8290-4da058719a10)

6. Luego de dar yes el sistema reboteara y nos pedira nuestro usuario y password

![image](https://github.com/user-attachments/assets/b9725971-e17b-4ffc-b4c1-26434487cf43)

7.Podemos ver que ya tenemso nuestra direccion IP

![image](https://github.com/user-attachments/assets/08b91dd6-8b39-4973-9b31-3e105f3c34d8)

8. Vamos al VMware y configuramos 

![image](https://github.com/user-attachments/assets/f7f92345-f7ca-4d14-9fa5-12b1b5645c19)

9. Como en la imagen 

![image](https://github.com/user-attachments/assets/e9a92834-0114-46d6-85ba-4b0c867b8a96)

10. Luego vamos a nuestra tarjeta de red en la Vmenet 1 

![image](https://github.com/user-attachments/assets/bf5a2628-57f2-479c-b9e3-ecf9b5d3f8ee)

11. Luego regresamos al VMware y configuramos en settings

![image](https://github.com/user-attachments/assets/1f07b677-17da-44c7-bb5b-4b6956d347d1)

12. Vamos a network adapter tal como la imagen 

![image](https://github.com/user-attachments/assets/38f3da60-cb68-4566-8aa3-1c098423289d)


13. Validamos ping 

![image](https://github.com/user-attachments/assets/2dc348c0-57e1-4399-ba0f-ad91f2ef9dbf)

14. Ingresamos por web y colocamos la ip 10.10.10.1

![image](https://github.com/user-attachments/assets/2fd2f329-5904-47c8-9332-66c5bbf171a1)

15. Finalmente accedemos al MM 

![image](https://github.com/user-attachments/assets/51fa440f-fcad-4eca-94de-de0b3157c2f7)
























