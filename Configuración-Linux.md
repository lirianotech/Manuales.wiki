# Procesos de configuración de Linux - Distribuciones
***
## Configuración de Reglas de IPTABLES
* Ver todas las reglas 
  > iptables -nL
* Borrar reglas DE iptables según el numero de línea (Eje: el 3 Significa que se borrara la linea 3): 
  > iptables -D INPUT 3
* Borrar todas las reglas:
  > iptables -F
***
* #### Descartar todos los paquete desde cualquier lugar, en caso que la configuración este en (Chanin INPUT (Policy ACCEPT))
   > iptables -P INPUT DROP
* #### Permitir todas las conexiones desde esta Red.
   > iptables -A INPUT -s 192.168.0.0/24 -j ACCEPT
* #### Permitir las conexiones al puerto 443 desde cualquier Red. (Para añadir otro puerto, solo hay que agregar otra regla y cambiar el numero)
   > iptables -A INPUT -s 0.0.0.0/0 -p tcp --dport 443 -j ACCEPT.
***


***