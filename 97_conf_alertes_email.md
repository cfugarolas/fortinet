# Configurar alertes per correu electrònic al FortiGate

Aquesta guia explica com preparar un compte de Gmail per enviar correus i com configurar el FortiGate perquè enviï alertes als destinataris indicats.

## 1. Crear un compte de Gmail i una contrasenya d'aplicació

Si encara no tens un compte dedicat per als avisos:

1. Ves a [accounts.google.com](https://accounts.google.com/) i crea un compte de Google gratuït.
2. Utilitza un compte dedicat als avisos del FortiGate, per exemple `reports@gmail.com`, i guarda'n les credencials de manera segura.
3. Inicia sessió amb aquest compte i obre **Compte de Google > Seguretat**.
4. Activa la **Verificació en dos passos** seguint les instruccions de Google.
5. Un cop activada, obre **Contrasenyes d'aplicació** des de la pàgina de Seguretat. Si no apareix, el compte pot no ser compatible amb aquesta funció; consulta les opcions de seguretat del compte o les polítiques de l'organització.
6. Crea una contrasenya d'aplicació amb un nom identificatiu, com ara `FortiGate`, i copia la contrasenya generada.

La contrasenya d'aplicació és diferent de la contrasenya habitual del compte de Google. Utilitza-la al FortiGate, no la contrasenya habitual. No la comparteixis ni la desis en aquest document. Si la revoques o en generes una altra, actualitza també la configuració del FortiGate.

## 2. Configurar el servidor de correu al FortiGate

Connecta't a la CLI del FortiGate amb un compte administrador i configura Gmail com a servidor SMTP. Substitueix el nom d'usuari per l'adreça completa del compte i el marcador de contrasenya per la contrasenya d'aplicació:

```text
config system email-server
    set server "smtp.gmail.com"
    set security starttls
    set port 587
    set authenticate enable
    set username "reports@gmail.com"
    set password "CONTRASENYA_D_APLICACIO"
end
```

***Quan introdueixis la contrasenya d'aplicació, escriu-la sencera i sense cap espai entre mig. Per exemple, `hola adeu avui demà` s'ha d'escriure com `holaadeuavuidema`.***

El port 587 utilitza STARTTLS. La disponibilitat i el nom de l'opció `security` poden variar segons la versió de FortiOS; comprova les opcions acceptades amb l'ajuda de la CLI (`set ?`) dins de `config system email-server`. Si la versió no admet STARTTLS, consulta la documentació corresponent a la versió de FortiOS abans de triar un altre mètode o port.

No deixis el marcador a la configuració: substitueix-lo per la contrasenya d'aplicació. No enganxis la contrasenya real en scripts, captures o documents compartits; configura-la des d'una sessió segura i evita desar la comanda en un historial compartit.

## 3. Configurar els destinataris i els tipus d'alerta

Configura els destinataris i els registres que han de generar avisos. Canvia les adreces d'exemple pels destinataris reals:

```text
config alertemail setting
    set email-interval 1
    set username "reports@gmail.com"
    set mailto1 "receptor1@gmial.com"
    set mailto2 "receptor2@gmail.com"
    set firewall-authentication-failure-logs enable
    set admin-login-logs enable
end
```

`email-interval` és l'interval, en minuts, entre els correus d'alerta. Adapta'l per evitar un volum excessiu de missatges. Les opcions d'alerta disponibles depenen de FortiOS; dins de `config alertemail setting`, utilitza `set ?` per consultar-ne les opcions i `show` o `get` per revisar la configuració actual. Activa només els tipus d'alerta que necessitis.

Els noms de les opcions poden variar segons la versió de FortiOS. Si una comanda no és acceptada, consulta l'ajuda de la CLI i la referència de comandes de la versió instal·lada.

## 4. Provar l'enviament

Des de la CLI, envia un correu de prova:

```text
diagnose log alertmail test
```

Comprova la bústia dels destinataris i també les carpetes de correu brossa. Si no arriba el missatge, verifica:

- Que el FortiGate té connectivitat a Internet i resol el nom `smtp.gmail.com`.
- Que la sortida al port 587 està permesa a la xarxa.
- Que l'autenticació està habilitada i el nom d'usuari és l'adreça completa de Gmail.
- Que has introduït la contrasenya d'aplicació vigent, no la contrasenya habitual del compte.
- Que els destinataris i les opcions d'alerta estan configurats correctament.
- Que la versió de FortiOS admet la configuració TLS indicada.

Per revisar la configuració i les opcions disponibles, entra al bloc corresponent de la CLI i utilitza `show`, `get` o `set ?`, segons el que admeti aquest bloc.
