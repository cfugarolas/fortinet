# Resum de les comandes CLI

Aquest document recull les comandes CLI i les comprovacions incloses a les guies del repositori. Adapta els valors d'exemple al teu entorn i verifica les opcions disponibles a la versió de FortiOS instal·lada.

## Índex

- [Primer accés al firewall](#primer-accés-al-firewall)
- [Ajustar les configuracions inicials](#ajustar-les-configuracions-inicials)
- [Configurar una IP estàtica al firewall](#configurar-una-ip-estàtica-al-firewall)
- [Verificar la llicència d'avaluació](#verificar-la-llicència-davaluació)
- [Configuració de les interfícies](#configuració-de-les-interfícies)
- [Activar l'autenticació de doble factor per correu](#activar-lautenticació-de-doble-factor-per-correu)
- [Configurar alertes per correu electrònic](#configurar-alertes-per-correu-electrònic)
- [Configuració bàsica del FortiGate 60F](#configuració-bàsica-del-fortigate-60f)
- [Restablir un FortiGate 60F](#restablir-un-fortigate-60f)
- [Configuració VPN IPsec](#configuració-vpn-ipsec)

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

## [Configuració de les interfícies](5_configuracio_interficies.md)

Consultar la configuració de totes les interfícies:

```bash
config system interface
show
end
```

Consultar la configuració actual d'una interfície, per exemple `port2`:

```bash
config system interface
edit "port2"
show
end
```

Configurar l'adreça IP, l'àlies i el rol WAN de `port2`. Substitueix els valors d'exemple pels del teu proveïdor:

```bash
config system interface
edit "port2"
set ip 60.89.123.1/30
set alias "ISP-1"
set role wan
next
end
```

Configurar `port3` per a un segon proveïdor:

```bash
config system interface
edit "port3"
set ip 45.32.12.1/30
set alias "ISP-2"
set role wan
next
end
```

## [Activar l'autenticació de doble factor per correu](96_activar_mfa_email.md)

Consultar els administradors configurats i localitzar el nom exacte del compte:

```bash
config system admin
show
end
```

Assignar una adreça de correu i activar el doble factor per al compte nou. Substitueix el nom i l'adreça pels valors reals:

```bash
config system admin
edit "admin_email"
set email-to "correu@gmail.com"
set two-factor email
next
end
```

Comprovar la configuració d'un compte concret:

```bash
config system admin
edit "admin_email"
show
next
end
```

Per a un usuari normal d'accés VPN, utilitza un compte local, no un compte de `config system admin`. Afegeix-lo al grup Firewall del túnel (per exemple, `VPN_IPSEC_GROUP`) i limita els recursos accessibles amb les polítiques VPN.

Consultar els usuaris locals existents des del context global:

```bash
show user local
```

Activar el doble factor per correu per a un usuari local existent. Substitueix el nom i l'adreça pels valors reals:

```bash
config user local
edit "usuari"
set email-to "usuari@gmail.com"
set two-factor email
next
end
```

## [Configurar alertes per correu electrònic](97_conf_alertes_email.md)

Configurar el servidor SMTP de Gmail. Substitueix el compte i introdueix la contrasenya d'aplicació de manera segura, sense desar-la en documents compartits:

```bash
config system email-server
set server "smtp.gmail.com"
set security starttls
set port 587
set authenticate enable
set username "reports@gmail.com"
set password "CONTRASENYA_APLICACIO"
end
```

Configurar els destinataris i els tipus d'alerta. Canvia els valors d'exemple pels necessaris:

```bash
config alertemail setting
set email-interval 1
set username "reports@gmail.com"
set mailto1 "receptor1@gmail.com"
set mailto2 "receptor2@gmail.com"
set firewall-authentication-failure-logs enable
set admin-login-logs enable
end
```

Enviar un correu de prova:

```bash
diagnose log alertmail test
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
show system interface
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

## [Configuració VPN IPsec](100_vpn_ipsec.md)

Consultar l'estat de les passarel·les IKE, els túnels IPsec i les rutes:

```bash
diagnose vpn ike gateway list
diagnose vpn tunnel list
get router info routing-table all
```
