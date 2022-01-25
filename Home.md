# Bienvenidos! Manuales de Procesos LirianoTech
***

## Pasos para la Activación de Windows Server 2016 y 2019

#### 1- Abrir la consola de PowerShell
#### 2- Ejecutar el Comando **slmgr.vbs -upk** para eliminar la clave de activación que trae el sistemas por defecto.
   **# slmgr.vbs -upk**
#### 3- Ejecutar el comando de activación de la nueva clave de activación **slmgr.vbs -ipk.**
  **# slmgr.vbs -ipk XXXXX-XXXXX-.......**
#### 4- Ejecutar el comando **slmgr.vbs -ato** para la activación del sistema.
   **# slmgr.vbs -ato**
***
## Mover Bases de datos de Exchenge Server

#### Si el nombre de la Base de datos contiene espacio se coloca la doble comilla y si también se van a mover los Log de la Base de datos.

-# Move-DatabasePath –Identity "ExchengeDatabaseName" –EdbFilePath "F:\FolderDB\ExchengeDatabaseName.edb" –LogFolderPath F:\FolderDB\LogDB

#### Si Solo se va mover la Base de datos 
-# Move-DatabasePath –Identity "ExchengeDatabaseName" –EdbFilePath "F:\FolderDB\ExchengeDatabaseName.edb"
***
***
## Habilitar agente de filtrado de correo no existente
******************************************************
Get-RecipientFilterConfig | fl    --Ver la configuracion y si esta habilitado este recipiente de correo
Set-RecipientFilterConfig - RecipientValidationEnabled $true   --Habilitarlo
Restart-Service MSExchengeTransport  --Reiniciar el Servicios de Transporte para aplicar la configuracion
***