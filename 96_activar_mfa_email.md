# Activar l'autenticació de doble factor per correu electrònic

Aquesta guia explica com activar l'autenticació de doble factor per correu electrònic en un compte administrador del FortiGate. En iniciar sessió, a més de la contrasenya, l'usuari haurà d'introduir el codi que el FortiGate envia a la seva adreça de correu.

Els noms de les opcions i la disponibilitat de l'autenticació per correu poden variar segons la versió de FortiOS. Si una comanda no és acceptada, consulta les opcions disponibles amb `set ?` dins del context corresponent i la documentació de la versió instal·lada.

## Abans de començar

- Inicia sessió amb un compte administrador que ja funcioni i que tingui permís per modificar administradors.
- Tingues a punt una adreça de correu a la qual el nou administrador pugui accedir.
- Configura i prova abans el servidor de correu de sortida del FortiGate. Pots seguir la guia [97. Configurar alertes per correu electrònic](97_conf_alertes_email.md). L'autenticació de doble factor necessita que el FortiGate pugui enviar el codi; configurar el destinatari per si sol no configura el servidor SMTP.
- Si és possible, conserva un altre compte administrador o un accés per consola fins que hagis comprovat que el nou inici de sessió funciona.

> Un compte amb el perfil `super_admin` té permisos molt amplis. Assigna'l només a persones de confiança que necessitin aquests permisos.

## 1. Crear un administrador nou

Des de la interfície gràfica del FortiGate, crea un compte administrador nou:

1. Obre la secció d'administradors. La ubicació del menú pot variar segons la versió de FortiOS.
2. Crea un usuari amb un nom identificatiu, per exemple `admin_email`.
3. Assigna-li el perfil `super_admin` si realment necessita permisos d'administració totals.
4. Defineix una contrasenya segura i introdueix l'adreça de correu que rebrà els codis.
5. Deixa desactivada l'autenticació de doble factor durant la creació inicial i desa l'usuari.

No activis encara el doble factor des de la interfície gràfica: en aquesta guia l'activarem des de la CLI. No modifiquis el compte administrador existent si l'objectiu és afegir un usuari nou.

## 2. Consultar els administradors des de la CLI

Connecta't a la CLI amb el compte administrador que ja funciona. Per consultar la configuració dels administradors:

```text
config system admin
    show
end
```

Localitza el nom exacte del compte nou. En els exemples següents s'utilitza `admin_email`; substitueix-lo pel nom que has creat.

## 3. Activar el doble factor per correu

Configura l'adreça de correu i selecciona el mètode `email` per al compte nou:

```text
config system admin
    edit "admin_email"
        set email-to "correu@gmail.com"
        set two-factor email
    next
end
```

Canvia `admin_email` pel nom exacte de l'usuari i `correu@gmail.com` per la seva adreça real. No escriguis aquí cap contrasenya ni cap codi de verificació.

Si l'usuari creat es diu `admin`, fes servir `edit "admin"`; `edit` selecciona la configuració d'aquell compte i no crea un altre nom d'usuari. Comprova amb `show` que has seleccionat l'usuari correcte abans de fer canvis, especialment si ja hi ha un compte amb aquest nom.

## 4. Comprovar la configuració i iniciar sessió

Torna a consultar la configuració per verificar que el compte tingui l'adreça correcta i que el segon factor sigui `email`:

```text
config system admin
    edit "admin_email"
        show
    next
end
```

Després:

1. Tanca la sessió actual o obre una finestra privada del navegador.
2. Inicia sessió amb el compte nou i la seva contrasenya.
3. Comprova que el codi arribi a l'adreça configurada i introdueix-lo quan el FortiGate el demani.
4. Confirma que pots entrar a l'entorn gràfic i que tens el nivell d'accés esperat.

Un cop configurat `set two-factor email`, és normal que l'usuari hagi de proporcionar un codi addicional en iniciar sessió. L'opció de doble factor i el mètode de correu també es poden veure a la configuració del compte a l'entorn gràfic; la ubicació exacta depèn de FortiOS.

## 5. Activar el doble factor per a un usuari local

Aquest procediment és per a un usuari local d'autenticació, no per a un compte administrador configurat a `config system admin`. Comprova primer que l'usuari local existeixi i que el servidor de correu del FortiGate estigui configurat i funcioni.

Des del context global de la CLI, consulta els usuaris locals:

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

Per verificar la configuració, torna al context global i executa `show user local`, o consulta el compte concret dins de `config user local`. Prova l'inici de sessió amb l'usuari i confirma que rep el codi abans de donar per acabada la configuració.

## Si el codi no arriba

- Confirma que `set email-to` conté l'adreça correcta.
- Comprova que el servidor SMTP estigui configurat i que el FortiGate pugui enviar correus. Revisa la guia [97. Configurar alertes per correu electrònic](97_conf_alertes_email.md).
- Revisa les carpetes de correu brossa i les regles de filtratge del proveïdor.
- Consulta els registres del FortiGate i les opcions disponibles a la CLI per a la versió instal·lada.
- Mantén l'accés alternatiu d'administració fins a resoldre el problema. No desactivis ni modifiquis l'únic compte amb què pots recuperar l'accés.

El doble factor per correu depèn de la seguretat i la disponibilitat del compte de correu. Protegeix també aquest compte i, si la versió i les polítiques de l'entorn ho permeten, considera un mètode MFA més robust.
