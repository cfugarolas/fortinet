# Resum de les comandes CLI

Aquest document recull les comandes CLI dels documents del repositori. S'hi aniran afegint els resums dels altres documents.

## [Primer accés al firewall](1_primer_acces_al_firewall.md)

Consultar les interfícies de xarxa:

```bash
get system interface
```

Consultar només les interfícies físiques:

```bash
get system interface physical
```

Consultar la configuració de `port1`:

```bash
config system interface
edit port1
show
```

Habilitar l'accés HTTP a `port1`:

```bash
config system interface
edit port1
append allowaccess http
show
end
```

Treure l'accés HTTP de `port1`:

```bash
config system interface
edit port1
unselect allowaccess http
show
end
```

## [Ajustar les configuracions inicials](2_ajustar_configuracions_inicials.md)

Comprovar la connectivitat a Internet des del Fortinet:

```bash
exec ping 8.8.8.8
```

## [Configurar una IP estàtica al firewall](3_configurar_ip_estatica_firewall.md)

Canviar el mode d'adreçament de `port1` a estàtic i assignar-hi una adreça IP. Substitueix l'adreça i el prefix d'exemple pels valors adequats a la teva xarxa:

```bash
config system interface
edit port1
set mode static
set ip 192.168.1.140/24
show
end
```

## [Verificar la llicència d'avaluació](4_verificacio_llicencia_eva.md)

Consultar l'estat i la informació general del Fortinet, inclosa la informació de la llicència:

```bash
get system status
```

## [Configuració bàsica del FortiGate 60F](98_configuracio_basica_f60.md)

Configurar la WAN `wan1` per rebre una adreça per DHCP, sense acceptar la ruta per defecte del servidor DHCP, i configurar la LAN `internal`:

```bash
config system interface
edit "wan1"
set mode dhcp
set defaultgw disable
set role wan
next
edit "internal"
set ip 192.168.10.1 255.255.255.0
set role lan
append allowaccess ping
next
end
```

Afegir la ruta estàtica per defecte a través del router `192.168.1.1`:

```bash
config router static
edit 1
set dst 0.0.0.0 0.0.0.0
set gateway 192.168.1.1
set device "wan1"
next
end
```

Crear una política de `internal` cap a `wan1` amb NAT i tots els serveis:

```bash
config firewall policy
edit 0
set name "LAN-a-Internet"
set srcintf "internal"
set dstintf "wan1"
set action accept
set srcaddr "all"
set dstaddr "all"
set schedule "always"
set service "ALL"
set nat enable
next
end
```

Comprovar la ruta, les interfícies i la connectivitat:

```bash
get router info routing-table all
get system interface physical
execute ping 192.168.1.1
execute ping 1.1.1.1
execute ping www.fortinet.com
execute ping-options reset
```

## [Restablir un FortiGate 60F](99_reset_fortinet.md)

Les ordres següents restableixen el dispositiu. Tria només l'opció adequada: el restabliment complet esborra la configuració i pot interrompre el servei. Quan es demani confirmació, escriu `y`.

Restabliment complet als valors de fàbrica:

```bash
execute factoryreset
```

Restabliment conservant les interfícies, les rutes estàtiques i els VDOM:

```bash
execute factoryreset2
```

Restabliment als valors de fàbrica i apagada del dispositiu:

```bash
execute factoryreset-shutdown
```
