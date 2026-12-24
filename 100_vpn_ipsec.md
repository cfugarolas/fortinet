# Configuració VPN IPsec

Aquesta guia mostra com configurar una VPN IPsec d'accés remot amb FortiClient al FortiGate 60F. A l'exemple es crea l'usuari local `usuari`, el grup `VPN_IPSEC_GROUP` i el túnel `vpn_ipsec`.

El túnel permet als usuaris remots obtenir una adreça dins la xarxa VPN i accedir als recursos accessibles des de la interfície `internal`.

## Abans de començar

Comprova que disposes de:

- Una interfície WAN pública i accessible des d'Internet. A l'exemple s'utilitza `wan1`.
- Accés a la interfície gràfica del FortiGate amb un usuari administrador.
- Una interfície LAN configurada, a l'exemple `internal`.
- Una clau precompartida única i llarga.
- Connexions UDP 500 i 4500 obertes si el trànsit o el client passa per NAT.

> **Seguretat:** no utilitzis la clau precompartida mostrada en configuracions d'exemple a un entorn real. Limita l'accés a l'interfície VPN i considera l'autenticació multifactor quan sigui possible.

## Valors de l'exemple

| Element | Valor |
| --- | --- |
| Usuari local | `usuari` |
| Grup Firewall | `VPN_IPSEC_GROUP` |
| Nom del túnel | `vpn_ipsec` |
| Tipus de plantilla | Remote Access |
| Tipus de dispositiu remot | FortiClient |
| Interfície entrant | `wan1` |
| Interfície LAN | `internal` |
| Rang IP dels clients | `10.212.134.200-10.212.134.210` |
| Màscara del rang | `255.255.255.0` |

El rang assignat als clients no s'ha de solapar amb el rang DHCP de la LAN ni amb altres xarxes que els clients hagin d'accedir.

## 1. Crear l'usuari local

Ves a **User & Authentication > User Definition** i obre l'assistent **Users/Groups Creation Wizard**.

![Selecció del tipus d'usuari](img/100/captura_vpn_ipsec_00.jpg)

Al primer pas, tria **Local User**. Aquesta opció emmagatzema les credencials al FortiGate i és adequada per al laboratori.

L'assistent també pot treballar amb altres tipus d'usuaris, com ara LDAP, RADIUS o SSO. Quan es tracta d'un entorn amb molts comptes, és preferible utilitzar un servidor d'identitat centralitzat en lloc de crear molts usuaris locals.

Introdueix el nom d'usuari i la contrasenya. A l'exemple, el nom és `usuari`.

![Introducció del nom d'usuari i la contrasenya](img/100/captura_vpn_ipsec_00.1.jpg)

La contrasenya de la captura està emmascarada. Fes servir una contrasenya única i guarda-la de manera segura; no la publiquis ni la comparteixis.

![Opció d'autenticació de dos factors](img/100/captura_vpn_ipsec_01.jpg)

En aquesta pantalla pots activar **Two-factor Authentication** perquè l'inici de sessió requereixi un segon factor, a més de la contrasenya. Activa-ho només si tens configurat el mètode o el token necessari per als usuaris. Per utilitzar un usuari local normal amb MFA per correu, deixa aquesta opció desactivada durant la creació i segueix [la guia d'MFA per correu](96_activar_mfa_email.md) després. No creïs aquest usuari a la secció d'administradors: afegeix-lo al grup Firewall que utilitza el túnel i limita l'accés amb les polítiques VPN.

![Configuració addicional i estat de l'usuari](img/100/captura_vpn_ipsec_02.jpg)

Revisa les opcions següents:

- Habilita **User Account Status** perquè el compte pugui autenticar-se.
- Completa les dades de contacte només si són necessàries per identificar l'usuari.
- Si cal MFA per correu, configura'l després de crear l'usuari seguint la guia d'MFA.
- Utilitza una contrasenya diferent per a cada usuari i no comparteixis el compte.

Prem **Submit** quan el compte sigui correcte.

## 2. Crear el grup Firewall

Ves a **User & Authentication > User Groups** i fes clic a **Create New**.

![Llista de grups d'usuaris](img/100/captura_vpn_ipsec_03.jpg)

Configura el nou grup amb aquests valors:

| Camp | Valor |
| --- | --- |
| Name | `VPN_IPSEC_GROUP` |
| Type | Firewall |
| Members | `usuari` |

![Creació del grup VPN_IPSEC_GROUP](img/100/captura_vpn_ipsec_04.jpg)

El tipus **Firewall** permet utilitzar el grup a les polítiques i a l'assistent de la VPN. També pots afegir més usuaris locals al grup si han de tenir els mateixos permisos d'accés.

## 3. Iniciar l'assistent de VPN

Ves a **VPN > IPsec Wizard** i executa un túnel nou.

![Pantalla inicial de la configuració VPN](img/100/captura_vpn_ipsec_05.jpg)

A la pàgina **VPN Setup**, introdueix:

- **Name:** `vpn_ipsec`
- **Template type:** `Remote Access`
- **Remote device type:** `FortiClient`

Prem **Next** per continuar.

## 4. Configurar l'autenticació

![Configuració de l'autenticació](img/100/captura_vpn_ipsec_06.jpg)

A **Authentication**, configura:

| Camp | Valor |
| --- | --- |
| Incoming Interface | `wan1` |
| Authentication method | Pre-shared Key |
| Pre-shared key | Una clau forta i secreta |
| User Group | `VPN_IPSEC_GROUP` |

La interfície entrant ha de ser la WAN a la qual es connecten els clients. En una configuració amb ISP o NAT intermedi, comprova que l'adreça pública i els ports siguen accessibles des d'Internet.

### Crear una clau precompartida segura

Per generar una clau aleatòria pots utilitzar el [generador de contrasenyes de 1Password](https://1password.com/password-generator/). A la configuració d'exemple s'han seleccionat 23 caràcters, amb nombres i símbols:

![Generador de contrasenyes segur de 1Password](img/100/captura_vpn_ipsec_06.5.jpg)

Abans d'utilitzar la clau generada, comprova aquests punts:

- Utilitza una longitud mínima de 20–23 caràcters.
- Inclou majúscules, minúscules, nombres i símbols.
- No reutilitzis una contrasenya d'un altre servei.
- Guarda la clau al gestor de contrasenyes i, si és possible, al perfil segur del FortiGate i FortiClient.
- No incloguis la clau real al document públic ni a una captura de pantalla.

Prem **Copy password** al generador i enganxa el resultat al camp **Pre-shared key** del FortiGate. No modifiquis ni acurtis la clau després de generar-la.

Prem **Next** quan la configuració sigui correcta.

## 5. Definir la política i les adreces dels clients

![Configuració de la xarxa i el rang dels clients](img/100/captura_vpn_ipsec_07.jpg)

A **Policy & Routing**, configura:

| Camp | Valor |
| --- | --- |
| Local Interface | `internal` |
| Local Address | `internal` |
| Client Address Range | `10.212.134.200-10.212.134.210` |
| Subnet Mask | `255.255.255.0` |

Tant `internal` com el rang proporcionat es poden adaptar a la xarxa real. Un rang petit és suficient quan només hi ha alguns usuaris, però ha de tenir capacitat per a tots els clients concurrents.

Si **Enable IPv4 Split Tunnel** està activat, només passa pel túnel el trànsit destinat a les xarxes locals indicades. Si es desactiva, tot el trànsit del client passarà pel FortiGate i caldrà configurar les polítiques i el NAT necessaris per a la sortida.

Prem **Next**.

## 6. Revisar les opcions del client

![Opcions disponibles al FortiClient](img/100/captura_vpn_ipsec_08.jpg)

A **Client Options**, pots activar les opcions següents:

- **Save Password:** permet que FortiClient recordi la contrasenya.
- **Auto Connect:** inicia la VPN quan el programa arrenca o quan es compleixen les condicions definides.
- **Always Up (Keep Alive):** intenta mantenir la connexió activa si la xarxa ho permet.

En l'exemple s'activa **Always Up (Keep Alive)**. En equips compartits o entorns amb polítiques estrictes, pots deixar desactivades les opcions que desa la contrasenya o que obren la VPN automàticament.

## 7. Revisar i crear la VPN

Abans de crear el túnel, comprova el resum generat:

![Resum final abans de crear la VPN](img/100/captura_vpn_ipsec_09.jpg)

El resum ha d'incloure, com a mínim:

- El grup de túnel dividit `vpn_ipsec_split`.
- Les interfícies de Phase 1 i Phase 2 `vpn_ipsec`.
- El rang d'adreces `vpn_ipsec_range`.
- La política remota a local `vpn_vpn_ipsec_remote`.
- El registre d'endpoint `vpn_ipsec`.

Si tots els valors són correctes, fes clic a **Create**. El FortiGate generarà els objectes, les interfícies i les polítiques necessàries.

## 8. Configurar FortiClient

Instal·la una versió de FortiClient compatible amb l'accés IPsec. Els noms exactes dels menús poden variar segons la versió i el sistema operatiu; en algunes versions l'opció és dins de **Remote Access > Configure VPN**.

1. Obre FortiClient i tria **Add a new connection** o **Configure VPN**.
2. Selecciona **IPsec VPN** com a tipus de connexió.
3. Omple els camps del perfil:

| Camp | Valor |
| --- | --- |
| Nom de la connexió | Un nom identificatiu, per exemple `Laboratori Fortinet` |
| Remote Gateway | Adreça IP pública o nom DNS públic del FortiGate |
| Authentication Method | Pre-shared Key |
| Pre-shared Key | La mateixa clau configurada al FortiGate |
| Username | `usuari` |

4. Desa el perfil i inicia la connexió.
5. Quan FortiClient ho demani, introdueix el nom d'usuari `usuari` i la contrasenya definida al FortiGate. Si la finestra de configuració permet seleccionar **Prompt on login**, és preferible no desar la contrasenya en un dispositiu compartit.
6. Accepta o desa el perfil. Si apareix un avís de certificat, valida que correspongui realment al FortiGate abans de continuar.

Utilitza com a **Remote Gateway** l'adreça pública del router o del FortiGate a la qual es pot arribar des d'Internet. Si el FortiGate és darrere d'un router NAT, aquest ha d'encaminar el trànsit IPsec cap a la interfície WAN corresponent. No utilitzis una adreça privada com a gateway quan el client estigui fora de la xarxa local.

La configuració del client ha de coincidir amb la del FortiGate: clau precompartida, mètode i versió IKE, i autenticació d'usuari. Si la versió de FortiClient mostra opcions avançades d'IKE o XAuth, utilitza els valors compatibles amb el túnel creat per l'assistent; no canviïs els paràmetres criptogràfics sense actualitzar també la configuració del FortiGate.

Quan la connexió s'estableixi, el client ha de rebre una adreça del rang `10.212.134.200-10.212.134.210`. Amb Split Tunnel activat, només les destinacions de xarxa local configurades al túnel passaran per la VPN; la resta del trànsit seguirà utilitzant la connexió habitual del client.

## 9. Comprovar el túnel

Des del FortiGate, executa:

```text
diagnose vpn ike gateway list
diagnose vpn tunnel list
get router info routing-table all
```

Des del client, comprova:

1. Que FortiClient mostra el túnel com a connectat.
2. Que el client ha rebut una IP del rang `10.212.134.200-10.212.134.210`.
3. Que pot fer ping a una adreça LAN del FortiGate, si el ping està habilitat.
4. Que pot accedir als recursos autoritzats per la política.

També pots revisar els paquets i el resultat de la política a **Log & Report > Forward Traffic** i a **Policy & Objects > Firewall Policy**.

## 10. Problemes habituals

- **No es completa IKE:** comprova l'adreça pública, la interfície `wan1`, els ports UDP 500 i 4500 i que la clau coincideix.
- **L'usuari no autentica:** confirma que `usuari` està habilitat i que pertany a `VPN_IPSEC_GROUP`.
- **El túnel connecta però no hi ha trànsit:** revisa les interfícies i les fonts de les polítiques, així com els objectes locals i VPN.
- **No hi ha adreces disponibles:** comprova que el rang VPN no està esgotat i que no solapa una xarxa existent.
- **No es resolen noms interns:** utilitza un servidor DNS intern accessible pels clients o configura el DNS al perfil VPN.
- **La connexió cau:** activa Keep Alive al client i revisa els temps d'inactivitat i els paràmetres de manteniment de la sessió.
