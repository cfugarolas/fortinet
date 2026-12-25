# Restablir un FortiGate amb el botó físic

Aquesta guia resumeix com utilitzar el botó de reinici extern dels models FortiGate que el tenen disponible. La nota tècnica de Fortinet inclou, entre d'altres, models de les sèries 40F, 60C/E/F, 70F/G, 80E/F, 90G, 100F i 120G. Confirma la compatibilitat del model concret abans de continuar.

## Abans de començar

- Confirma al manual del model que el dispositiu disposa d'un botó de reinici extern i que aquesta funció està habilitada.
- Desa una còpia de seguretat recent de la configuració, si és possible.
- Si el FortiGate es gestiona remotament, prepara accés local o per consola abans de continuar.

> ⚠️ **Atenció:** el restabliment de fàbrica esborra la configuració personalitzada, inclosos els comptes d'administració, les interfícies, les polítiques, les rutes i les VPN. Després caldrà restaurar una còpia de seguretat o tornar a configurar el dispositiu.

El restabliment no actualitza ni canvia la versió de FortiOS: el dispositiu s'iniciarà amb el firmware que ja tenia instal·lat.

## Procediment general

1. Localitza el botó identificat com `RESET` o `BLE/RESET`. Pot ser al panell frontal o posterior; consulta el manual del model per trobar-ne la ubicació exacta. La captura següent mostra on es troba al dispositiu de l'exemple:

   ![Ubicació del botó RESET](img/95/captura_reset_01.jpg)

2. Reinicia el FortiGate. Si cal, desconnecta'l de l'alimentació, espera almenys 10 segons i torna'l a connectar.
3. Observa el LED d'estat durant l'arrencada. En la seqüència descrita per Fortinet, espera que parpellegi lentament i mantén premut el botó fins que parpellegi més ràpid, senyal que s'ha activat el restabliment.
4. Deixa que el dispositiu completi el procés i torni a iniciar-se. No el desconnectis mentre s'està restablint.
5. Connecta't amb els valors d'accés predeterminats corresponents al model i configura'l de nou o restaura la còpia de seguretat.

La finestra per prémer el botó és limitada i no és igual en tots els models ni en totes les versions de FortiOS. No assumeixis un temps fix: segueix la seqüència i els indicadors LED documentats per al dispositiu concret. Si no es produeix el patró d'activació, no mantinguis el botó premut a l'atzar; consulta la documentació del model.

## Si el gestiones remotament

El restabliment pot eliminar l'adreça IP i les opcions d'accés remot actuals. No l'iniciïs sense tenir accés físic o per consola i un pla per recuperar la gestió del dispositiu.

Per restablir un FortiGate 60F des de la consola, consulta també [Restablir un FortiGate 60F](99_reset_fortinet.md).

## Font i compatibilitat

La disponibilitat del botó depèn del model. Consulta el manual del dispositiu i la [nota tècnica de Fortinet sobre el restabliment amb el botó extern](https://community.fortinet.com/fortigate-3/technical-tip-how-to-reset-to-factory-default-configuration-using-external-button-100037) per confirmar els models compatibles i el patró d'activació vigent.
