# Activar l'autenticació de doble factor per correu electrònic

Aquesta guia explica com activar l'autenticació de doble factor per correu electrònic en un compte administrador o en un usuari local normal del FortiGate. En autenticar-se, a més de la contrasenya, l'usuari haurà d'introduir el codi que el FortiGate envia a la seva adreça de correu.

Els noms de les opcions i la disponibilitat de l'autenticació per correu poden variar segons la versió de FortiOS. Si una comanda no és acceptada, consulta les opcions disponibles amb `set ?` dins del context corresponent i la documentació de la versió instal·lada.

## Per què configurar el MFA per correu des de la CLI?

En moltes versions de FortiOS, la interfície gràfica permet activar el doble factor o configurar el servidor de correu, però no ofereix l'opció específica **Email** per a cada usuari. La configuració SMTP només indica al FortiGate com enviar correus; no selecciona el correu com a segon factor ni assigna l'adreça del destinatari a l'usuari. Per això, quan aquesta opció no apareix a la GUI, cal configurar el mètode i el destinatari des de la CLI amb `set two-factor email` i `set email-to`.

La disponibilitat de l'opció a la GUI varia segons la versió de FortiOS i el tipus de compte. En algunes versions pot ser possible configurar-la des de la interfície gràfica; comprova les opcions de la versió instal·lada. Si la GUI no permet seleccionar **Email**, consulta també l'ajuda de la CLI (`set ?`) dins de `config system admin` per a un administrador o `config user local` per a un usuari local.

## Abans de començar

- Inicia sessió amb un compte administrador que ja funcioni i que tingui permís per modificar la configuració necessària.
- Tingues a punt una adreça de correu a la qual l'usuari que configuris pugui accedir.
- Configura i prova abans el servidor de correu de sortida del FortiGate. Pots seguir la guia [configurar alertes per correu electrònic](97_conf_alertes_email.md). L'autenticació de doble factor necessita que el FortiGate pugui enviar el codi; configurar el destinatari per si sol no configura el servidor SMTP.
- Conserva l'accés administratiu actual fins que hagis comprovat que la configuració i l'inici de sessió funcionen.

> Un compte amb el perfil `super_admin` té permisos molt amplis. Assigna'l només a persones de confiança que necessitin aquests permisos.

## 1. Crear un administrador nou

Des de la interfície gràfica del FortiGate, crea un compte administrador nou:

1. Obre la secció d'administradors. La ubicació del menú pot variar segons la versió de FortiOS.
2. Crea un usuari amb un nom identificatiu, per exemple `admin_fortigate`.
3. Assigna-li el perfil `super_admin` si realment necessita permisos d'administració totals.
4. Defineix una contrasenya segura i introdueix l'adreça de correu que rebrà els codis.
5. Deixa desactivada l'autenticació de doble factor durant la creació inicial i desa l'usuari.

No activis encara el doble factor des de la interfície gràfica: en aquesta guia l'activarem des de la CLI. No modifiquis el compte administrador existent si l'objectiu és afegir un usuari nou.

> **Avís:** No provis mai d'activar el doble factor al compte administrador `admin`. Si hi ha una errada de configuració o el FortiGate no té connexió a Internet per enviar el codi, et pots quedar sense accés al firewall. Configura'l en un compte administrador nou i conserva el compte actual com a accés alternatiu.

## 2. Consultar els administradors des de la CLI

Connecta't a la CLI amb el compte administrador que ja funciona. Per consultar la configuració dels administradors:

```text
config system admin
    show
end
```

![Exemple de la sortida de la comanda show dels administradors](img/96/captura_mfa_01.jpg)

Localitza el nom exacte del compte nou. En els exemples següents s'utilitza `admin_fortigate`; substitueix-lo pel nom de l'usuaru administrador que has creat.


## 3. Activar el doble factor per correu

Configura l'adreça de correu i selecciona el mètode `email` per al compte nou:

```text
config system admin
    edit admin_fortigate
        set email-to "correu_admin_fortigate@gmail.com"
        set two-factor email
    next
end
```

Canvia `admin_fortigate` pel nom exacte de l'usuari administrador i `correu_admin_fortigate@gmail.com` per la seva adreça real. No escriguis aquí cap contrasenya ni cap codi de verificació.

> ⚠️ **No facis servir `edit "admin"` per activar-hi el doble factor.** `edit` selecciona la configuració d'aquell compte; per tant, comprova amb `show` que has seleccionat el compte nou abans de fer canvis.

## 4. Comprovar la configuració i iniciar sessió

Torna a consultar la configuració per verificar que el compte tingui l'adreça correcta i que el segon factor sigui `email`:

```text
config system admin
    edit admin_fortigate
        show
    next
end
```

Després:

1. Tanca la sessió actual o obre una finestra privada del navegador.
2. Inicia sessió amb el compte nou i la seva contrasenya.
3. Comprova que el codi arribi a l'adreça configurada i introdueix-lo quan el FortiGate el demani.
4. Confirma que pots entrar a l'entorn gràfic i que tens el nivell d'accés esperat.

![Pantalla d'inici de sessió que demana el codi MFA enviat per correu](img/96/captura_mfa_02.jpg)

> **Exemple:** Després d'introduir el nom d'usuari i la contrasenya, el FortiGate indica que enviarà un codi a l'adreça associada al compte, que es mostra parcialment oculta. Quan rebis el missatge, introdueix el codi al camp **Token Code** i selecciona **Login**. El text i l'aspecte poden variar segons la versió de FortiOS.

L'opció de doble factor i el mètode de correu també es poden veure a la configuració del compte a l'entorn gràfic; la ubicació exacta depèn de FortiOS.

## 5. Configurar un usuari normal amb MFA només per a la VPN

Per donar accés a la VPN a una persona sense permisos d'administració, utilitza un usuari local normal. No el creïs a **System > Administrators** ni a `config system admin`: un usuari local no és un administrador del FortiGate.

1. Crea o selecciona un usuari de tipus **Local User** a **User & Authentication > User Definition**. Defineix una contrasenya segura i una adreça de correu accessible.
2. Afegeix aquest usuari al grup Firewall que utilitza el túnel VPN. Per a l'exemple de la guia [Configuració VPN IPsec](100_vpn_ipsec.md), és `VPN_IPSEC_GROUP`. Si el grup encara no existeix, crea'l seguint aquella guia.
3. Comprova que el túnel VPN i les polítiques només donin accés als recursos que aquest usuari necessita. Ser membre del grup VPN no li dona permisos d'administració, però les polítiques VPN determinen a quines xarxes i serveis pot accedir.
4. Assegura't que el servidor de correu del FortiGate estigui configurat i funcioni; consulta [Configurar alertes per correu electrònic](97_conf_alertes_email.md).

Des del context global de la CLI, consulta els usuaris locals i comprova el nom exacte:

```text
show user local
```

Després, configura el correu i activa el segon factor per a l'usuari existent. Substitueix `usuari` i l'adreça d'exemple pels valors reals:

```text
config user local
    edit "usuari"
        set email-to "usuari@gmail.com"
        set two-factor email
    next
end
```

La configuració MFA pertany al compte local, no a una VPN concreta. Perquè aquest compte utilitzi el MFA només en aquest cas, dedica'l a l'accés VPN i no el facis servir per a altres serveis. Prova la connexió amb FortiClient i confirma que el codi arribi i que l'usuari només pugui accedir als recursos permesos per les polítiques VPN. Comprova també que la versió de FortiOS i el mètode d'autenticació del túnel admetin el doble factor per correu.

## Si el codi no arriba

- Confirma que `set email-to` conté l'adreça correcta.
- Comprova que el servidor SMTP estigui configurat i que el FortiGate pugui enviar correus. Revisa la guia [Configurar alertes per correu electrònic](97_conf_alertes_email.md).
- Revisa les carpetes de correu brossa i les regles de filtratge del proveïdor.
- Consulta els registres del FortiGate i les opcions disponibles a la CLI per a la versió instal·lada.
- Mantén l'accés alternatiu d'administració fins a resoldre el problema. No desactivis ni modifiquis l'únic compte amb què pots recuperar l'accés.

El doble factor per correu depèn de la seguretat i la disponibilitat del compte de correu. Protegeix també aquest compte i, si la versió i les polítiques de l'entorn ho permeten, considera un mètode MFA més robust.
