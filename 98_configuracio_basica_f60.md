# Configuració bàsica d'un FortiGate 60F després del restabliment

Aquesta guia configura una sortida a Internet bàsica amb una WAN que rep l'adreça per DHCP d'un router, una LAN, una ruta estàtica per defecte i una política que permet navegar. Pots fer la configuració des de la interfície gràfica o des de la CLI de FortiOS.

## Abans de començar

- Connecta't per consola o a l'adreça de gestió de fàbrica i inicia sessió com a administrador.
- Confirma els noms reals de les interfícies:

  ```text
  get system interface physical
  show system interface
  ```

  En aquesta guia la WAN és `wan1` i la LAN del FortiGate 60F és `internal`, que agrupa els ports de la xarxa local. Connecta els equips a un dels ports que pertanyen a `internal`; no cal canviar el nom ni separar els ports del grup.
- El router de l'exemple és `192.168.1.1` i assigna per DHCP una IP `192.168.1.x` a la WAN. La LAN ha de tenir una subxarxa diferent; per això s'utilitza `192.168.10.0/24`, no la subxarxa de fàbrica `192.168.1.0/24`.
- Adapta les adreces IP si el router o la xarxa local utilitzen valors diferents.

Exemple utilitzat:

| Interfície | Adreça d'exemple | Màscara |
| --- | --- | --- |
| WAN (`wan1`) | Assignada per DHCP (`192.168.1.x`) | Assignada per DHCP |
| Gateway del router | `192.168.1.1` | — |
| LAN (`internal`) | `192.168.10.1` | `255.255.255.0` |

## Configuració des de l'entorn gràfic

Els noms dels menús poden variar lleugerament segons la versió de FortiOS. Connecta't a la interfície web per la LAN; en aquest F60 la interfície LAN és `internal`.

### 1. Configurar la WAN i la LAN (entorn gràfic)

1. Ves a **Network > Interfaces** i edita `wan1`.
2. Selecciona **Addressing mode: DHCP** i el rol **WAN**.
3. Desactiva **Retrieve default gateway from server** (o l'opció equivalent). Així s'utilitzarà la ruta estàtica que crearàs al pas següent, sense una ruta per defecte duplicada.
4. No habilitis accés administratiu a la WAN i desa els canvis.
5. Edita la interfície LAN agrupada `internal`:
   - Configura l'adreça `192.168.10.1` amb màscara `255.255.255.0`.
   - Selecciona el rol **LAN**.
   - Habilita **PING** per a les proves. Conserva l'accés HTTPS/SSH necessari per administrar el FortiGate.
   - Desa els canvis.

Si estàs connectat per la LAN amb l'adreça de fàbrica, en canviar-ne la IP perdràs temporalment la sessió. Configura l'ordinador a la subxarxa `192.168.10.0/24` i torna a connectar-te a `https://192.168.10.1`.

### 2. Afegir la ruta estàtica per defecte (entorn gràfic)

1. Ves a **Network > Static Routes** i selecciona **Create New**.
2. Configura:
   - **Destination:** `0.0.0.0/0` (o `0.0.0.0` amb màscara `0.0.0.0`).
   - **Gateway:** `192.168.1.1`.
   - **Interface:** `wan1`.
3. Desa la ruta.

### 3. Crear la política de sortida a Internet (entorn gràfic)

1. Ves a **Policy & Objects > Firewall Policy** i selecciona **Create New**.
2. Configura la política:
   - **Name:** `LAN-a-Internet`.
   - **Incoming interface:** `internal`.
   - **Outgoing interface:** `wan1`.
   - **Source:** `all`.
   - **Destination:** `all`.
   - **Schedule:** `always`.
   - **Service:** `ALL`.
   - **Action:** `ACCEPT`.
   - **NAT:** activat.
3. Desa-la i comprova que queda per sobre de qualsevol regla que denegui aquest trànsit.

`ALL` és més permissiu del que normalment convé. Quan hagis verificat la connexió, restringeix els serveis als necessaris (per exemple, DNS, HTTP i HTTPS) i limita els equips d'origen si escau.

Després de generar trànsit des d'un equip LAN, pots comprovar a **Network > Interfaces** que `wan1` ha rebut una IP `192.168.1.x`, a **Network > Static Routes** que hi ha la ruta per defecte i als comptadors de la política que aquesta rep trànsit.

## Configuració des de la CLI

### 1. Configurar la WAN i la LAN (CLI)

Configura la WAN perquè obtingui l'adreça per DHCP. `defaultgw disable` evita que el FortiGate instal·li també una ruta per defecte dinàmica; més avall s'afegeix explícitament la ruta estàtica cap a `192.168.1.1`. La interfície LAN és `internal`:

```text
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

No habilitis accés administratiu a la WAN. `append allowaccess ping` permet provar la connectivitat amb la interfície LAN sense eliminar altres mètodes d'administració que ja hi pugui haver.

Si estàs connectat per la LAN amb l'adreça de fàbrica, en canviar-ne la IP perdràs temporalment la sessió d'administració. Reconfigura l'adreça del teu ordinador dins la nova subxarxa i torna a connectar-te a `https://192.168.10.1`.

Connecta el cable del proveïdor a `wan1` i els equips o el commutador de la xarxa interna al port LAN corresponent.

### 2. Afegir la ruta estàtica per defecte (CLI)

La ruta `0.0.0.0/0` envia cap al router el trànsit destinat a qualsevol xarxa no local:

```text
config router static
    edit 1
        set dst 0.0.0.0 0.0.0.0
        set gateway 192.168.1.1
        set device "wan1"
    next
end
```

### 3. Crear la política de sortida a Internet (CLI)

La política permet el trànsit de `internal` cap a la WAN i activa NAT perquè els equips locals surtin amb l'adreça WAN del FortiGate:

```text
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

`ALL` permet tots els serveis i protocols, tal com es demana, però és més permissiu del que normalment convé. Quan hagis verificat la connexió, restringeix els serveis als necessaris (per exemple, DNS, HTTP i HTTPS) i limita els equips d'origen si escau.

### 4. Configurar i provar un equip de la LAN

Per fer una prova sense configurar un servidor DHCP al FortiGate, posa temporalment aquests valors al dispositiu:

- **Adreça IP:** `192.168.10.10`
- **Màscara:** `255.255.255.0`
- **Gateway:** `192.168.10.1`
- **DNS:** `1.1.1.1` (o el DNS de la xarxa)

Des del FortiGate, comprova que la WAN ha rebut una adreça `192.168.1.x`, que la ruta per defecte apunta a `192.168.1.1` i que hi ha connectivitat:

```text
get router info routing-table all
get system interface physical
execute ping 192.168.1.1
execute ping 1.1.1.1
execute ping www.fortinet.com
execute ping-options reset
```

Des de l'equip connectat a la LAN, comprova:

1. Que l'adreça, el gateway i el DNS configurats són els esperats.
2. Que respon el gateway amb `ping 192.168.10.1`.
3. Que `ping 1.1.1.1` funciona. Si no respon, prova d'obrir una pàgina HTTPS: alguns proveïdors bloquegen el ping.
4. Que la resolució DNS funciona amb `nslookup www.fortinet.com` i que es pot obrir una pàgina web.

Si el ping a la LAN funciona però no hi ha sortida a Internet, revisa la ruta per defecte, la política (interfícies d'entrada/sortida i NAT), la configuració del gateway de l'ISP i els comptadors de la política a la interfície gràfica.
