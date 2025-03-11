# Zabbix Installation
---
## Enviroment preparation

### Zabbix Server

1.  In VMware in Virtual Network Editor create the network that we are going to use.
![image](https://github.com/user-attachments/assets/61e46072-0b40-4ce2-b493-e6c7cc1ff0be)

2.  Pick the network that we just created in the Network Adapter parameters of all of our machines
![image-1](https://github.com/user-attachments/assets/b8044894-21f3-47d1-a54b-ef33bc75cbb0)

3. To install the operational system of our machine we have to chose the image (ISO) which we are going to use.
![image-2](https://github.com/user-attachments/assets/cacf8395-f23f-4583-b05b-fa2d75ea4a72)

4.  Start the machine and tap Enter as soon as we see "Try or Install Ubuntu Server"
![image-3](https://github.com/user-attachments/assets/413c6ab6-e330-4402-b69e-f5758d8b6066)
It can take a moment.

5.  On the Welcome screen choose your prefered language. In my case it's English.
![image-4](https://github.com/user-attachments/assets/f3f4ed73-6c23-4b4e-81e3-fd9be1f677ec)

6. If there's an update available - you can install it.
![image-5](https://github.com/user-attachments/assets/1c867485-fda8-466c-af15-1045dafd192b)

Wait a moment while it's installing.

![image-6](https://github.com/user-attachments/assets/96933122-e5ba-48bf-ae6e-346339e5dffe)

7.  Chose your keyboard layout.
![image-7](https://github.com/user-attachments/assets/8e962a54-daca-474e-9ce4-75645cf1d1d2)

> ⚠️ In the next steps make sure that the keyboard layout is the one that you chose. If it's not -restart the installation.

8. Chose the installation type. In my case I chose Ubuntu Server.
![image-8](https://github.com/user-attachments/assets/79909a09-e06b-4485-8b80-171a9e8fe24d)

9. Specify the DNS
![image-9](https://github.com/user-attachments/assets/34721f26-4e5f-42e3-a08a-a692f09c465b)

> ⚠️ In the context of our school it's necessary to set the Name Server (DNS) of our school (i.e.: the one our physical machine uses). The DNS like 8.8.8.8 won't work.


10. I don't have a proxy, so I skip to the next step.
![image-10](https://github.com/user-attachments/assets/69c88a81-d3c7-4eab-bade-3335692e4117)

11.  Ubuntu archive mirror configuration. I use the mirror by default, if you have another - you may use it. In this step we can also see if the machine has the Internet access.
![image-11](https://github.com/user-attachments/assets/8957111f-a3ca-496f-9129-02e92dedccbe)

12. Storage configuration. I use the configurations by default.
![image-12](https://github.com/user-attachments/assets/18e0c31a-3a68-476a-88a0-714446267b44)

Check the storage configurations, change if needed.
![image-13](https://github.com/user-attachments/assets/f298c6ab-6304-4bb7-96bc-b0681edb6e00)

13. In Profile Configuration I put the name of the server, username which is going to be used and password.
![image-14](https://github.com/user-attachments/assets/68cddc09-eef3-416d-9973-d88709050371)

14. Upgrade to Ubuntu Pro - I use the values by default.
![image-15](https://github.com/user-attachments/assets/4859079a-5146-4c95-b44e-605e811108e8)

15. Install OpenSSH server to be able to access our machine remotly (using SSH clients such as [PuTTY](https://www.putty.org/), [Termius](https://termius.com/) etc )
![image-16](https://github.com/user-attachments/assets/e50a417f-1cdc-4adc-b3f0-e06359dc0caa)

16. I don't need those snaps, so i go to the next step.
![image-17](https://github.com/user-attachments/assets/fecd59a3-b31e-466a-be94-07358c122176)

17. Installation is in progress, I wait a moment.
![image-18](https://github.com/user-attachments/assets/3ef5b41f-1de8-4ff6-b0d8-381faf25c9a0)

### Server Web
I do the same thing with the server the server Web (SRV-YK-WEB).
![image-19](https://github.com/user-attachments/assets/8236e9a6-9705-489f-8531-733a030f12f5)

![image-20](https://github.com/user-attachments/assets/b7198c7a-a1ce-4d94-98cb-5e1763257111)




















