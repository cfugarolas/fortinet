# Guia de configuració de firewalls Fortinet

Repositori amb instruccions i exemples per configurar un firewall Fortinet en un entorn de laboratori. Els documents inclouen passos des de la interfície web i des de la línia d'ordres (CLI).

## Índex de documents

| Document | Descripció |
| --- | --- |
| [1. Primer accés al firewall](1_primer_acces_al_firewall.md) | Consulta de les interfícies, activació o desactivació de l'accés HTTP a `port1` i configuració inicial des del navegador. |
| [2. Ajustar les configuracions inicials](2_ajustar_configuracions_inicials.md) | Comprovació de la connectivitat, configuració inicial del port d'administració i ajustos bàsics del sistema. |
| [3. Configurar una IP estàtica al firewall](3_configurar_ip_estatica_firewall.md) | Canvi de `port1` de DHCP a una adreça IP estàtica, tant des de la interfície web com des de la CLI. |
| [4. Verificar la llicència d'avaluació](4_verificacio_llicencia_eva.md) | Consulta de l'estat de la llicència d'avaluació del Fortinet. |
| [5. Configuració de les interfícies](5_configuracio_interficies.md) | Guia per consultar i configurar les interfícies de xarxa del Fortinet. |
| [95. Restablir amb el botó físic](95_boton_reset.md) | Precaucions i procediment general de restabliment de fàbrica amb el botó extern, segons el model. |
| [96. Activar l'autenticació de doble factor per correu](96_activar_mfa_email.md) | Creació d'un usuari administrador i activació del doble factor per correu des de la CLI. |
| [97. Configurar alertes per correu electrònic](97_conf_alertes_email.md) | Creació d'un compte de Gmail amb contrasenya d'aplicació i configuració de les alertes per correu al FortiGate. |
| [98. Configuració bàsica del FortiGate 60F](98_configuracio_basica_f60.md) | Guia gràfica i CLI per a la WAN per DHCP, la LAN `internal`, la ruta estàtica, la política NAT i les proves de connexió. |
| [99. Restablir un FortiGate 60F](99_reset_fortinet.md) | Restabliment de fàbrica des de la CLI, opcions de restabliment i accés després del reinici. |
| [100. Configuració VPN IPsec](100_vpn_ipsec.md) | Creació d'una VPN IPsec d'accés remot amb FortiClient, usuari local, grup Firewall i verificació. |
| [Resum de comandes CLI](resum_comandes_cli.md) | Recull de les comandes utilitzades als documents de configuració. |

## Recomanacions

- Segueix els documents en ordre, especialment si és el primer accés al firewall.
- Adapta les adreces IP i altres valors d'exemple a la teva xarxa.
- Abans d'assignar una IP estàtica, comprova que no estigui en ús ni es pugui assignar a un altre dispositiu pel servidor DHCP.
