Pasos para realizar una sincronización autoritativa de datos de la carpeta SYSVOL (Active Directory) mediante la replicación del sistema de archivos distribuido - DFSR

1- Detener el Servicios Service DFS Replicacion (Stop)
2--Entra a la ADSI Edit e ir a la Rura: OU=Domain Controllers, ServerName, CN=DFSR-LocalSetting, CN=Domain System Volume, CN=Sysvol Subcription
3- Poner todos los DC01 y DC02 el registro msDFSR-Enabled en False (msDFSR-Enabled=true)
4- Poner el DC01 e registro msDFSR-Options en 1
6- En DC01 ejecutar el commando "repadmin /syncall /APed"
7- Iniciar (Start) el Service DFS Replicacion en DC01 y DC02
7- Luego en DC01 Y DC02 ejecutar el commando "dfsrdiag /pollad"
10- Volver a colocar el registro msDFSR-Enabled en true (msDFSR-Enabled=true) en los DC01 Y DC02
11- Luego en DC01 ejecutar el commando "dfsrdiag /pollad"
12- Luego en PROMESEVSADC02 ejecutar el commando " dfsrdiag /pollad "
13- En el PROMESEVSADC01 ejecutar el commando - "repadmin /syncall /APed"
14- en PROMESEVSADC02 ejecutar el commando "dfsrdiag /pollad"

Link de Ayuda: https://www.dell.com/support/kbdoc/es-co/000207115/c%C3%B3mo-realizar-una-sincronizaci%C3%B3n-autoritativa-de-datos-de-sysvol-mediante-la-replicaci%C3%B3n-del-sistema-de-archivos-distribuido