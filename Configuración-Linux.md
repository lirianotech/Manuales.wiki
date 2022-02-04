# Procesos de configuración de Linux - Distribuciones
***
## Configuración de Reglas de IPTABLES
* Ver todas las reglas 
  -#iptables -nL
* Borrar reglas DE iptables: 
  -#iptables -D INPUT 3
* Borrar todas las reglas:
  -# iptables -F
***
* iptables -P INPUT DROP  --Descartar todo los paquete desde cualquier lugar, en caso que el la configuración este en (Chanin INPUT (Policy ACCEPT))
* iptables -A INPUT -s 192.168.0.0/24 -j ACCEPT
* iptables -A INPUT -s 0.0.0.0/0 -p tcp --dport 443 -j ACCEPT
***