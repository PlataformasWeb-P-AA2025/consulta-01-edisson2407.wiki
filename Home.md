# Guía de Instalación de MongoDB en Windows

## Requisitos previos

- Windows 10 o superior (64-bit)
- Conexión a internet
- Permisos de administrador

---

## Paso 1: Descargar MongoDB

1. Ve al sitio oficial: [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
2. Selecciona:
   - *Version*: la más reciente estable
   - *OS*: Windows
   - *Package*: MSI
3. Haz clic en *Download*

---

## Paso 2: Instalar MongoDB

1. Ejecuta el instalador .msi.
2. Elige *Complete* como tipo de instalación.
3. Marca la opción *"Install MongoDB as a Service"* (por defecto).
4. Marca también la opción *"Install MongoDB Compass"* si deseas instalar la interfaz gráfica.
5. Haz clic en *Next* hasta finalizar la instalación.

![image](https://github.com/user-attachments/assets/cc266beb-b5c9-40bf-b690-754d6e79b9d4)
![image](https://github.com/user-attachments/assets/0ccb115b-4b4a-483d-b924-263c3e484392)
![image](https://github.com/user-attachments/assets/7fde102f-ba8c-409a-b042-b5247f0f1101)
---

## Paso 3: Configurar las variables de entorno

1. Abre el *Explorador de archivos* y ve a:

   
   C:\Program Files\MongoDB\Server\<versión>\bin
   

2. Copia esta ruta.

3. En el buscador de Windows escribe variables de entorno y selecciona *"Editar las variables de entorno del sistema"*.

4. En la sección *Variables del sistema*, busca y selecciona Path, luego haz clic en *Editar*.

5. Haz clic en *Nuevo* y pega la ruta copiada.

6. Acepta los cambios en todas las ventanas.

---

## Paso 4: Verificar la instalación

1. Abre la *línea de comandos (CMD)*.
2. Escribe:

   bash
   mongo --version
   

   Deberías ver la versión instalada de MongoDB.

---

## Paso 5: Iniciar MongoDB

### Si elegiste instalarlo como servicio:

MongoDB ya se estará ejecutando en segundo plano.

Puedes verificar con:

bash
services.msc


Busca MongoDB en la lista de servicios.

### Si prefieres iniciarlo manualmente:

1. Crea una carpeta para los datos:

   bash
   mkdir C:\data\db
   

2. Luego ejecuta en CMD:

   bash
   mongod --dbpath C:\data\db
   

---

## Paso 6: Usar el shell de MongoDB

1. Abre una nueva terminal.
2. Escribe:

   bash
   mongo
   

   Esto abrirá el shell de MongoDB conectado a tu base local.

---

## Recursos adicionales

- [Documentación oficial MongoDB](https://www.mongodb.com/docs/manual/)
- [MongoDB Compass](https://www.mongodb.com/products/compass)