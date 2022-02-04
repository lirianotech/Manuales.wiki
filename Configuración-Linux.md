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
iptables -P INPUT DROP  --Descartar todo los paquete desde cualquier lugar, en caso que el la configuración este en (Chanin INPUT (Policy ACCEPT))
iptables -A INPUT -s 172.17.3.0/24 -j ACCEPT
iptables -A INPUT -s 10.70.69.0/25 -j ACCEPT
iptables -A INPUT -s 172.125.12.0/23 -j ACCEPT
iptables -A INPUT -s 0.0.0.0/0 -p tcp --dport 443 -j ACCEPT
***