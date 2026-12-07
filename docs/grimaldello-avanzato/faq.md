# F.A.Q.

### Lo script è gratuito?

Sì, IFRP Modding by Fefeccio lo offre gratuitamente.

### Funziona con ESX o QBCore?

Lo script usa `ox_lib`, `ox_inventory` e `oxmysql`. Prima di installarlo, controlla che la tabella dei veicoli corrisponda a `Config.Database`.

### Serve `lb-tablet`?

No. Serve solo se vuoi la segnalazione alla polizia con `Config.Dispatch.mode` = `'lb-tablet'`. Altrimenti puoi usare `event` oppure `none`.

### Il grimaldello si rompe sempre?

No. La rottura dipende da `Config.BreakChance`.

### Posso cambiare il tempo tra un tentativo e l'altro?

Sì, con `Config.Cooldown`.

### Un veicolo scassinato resta rubato?

Va nel garage RUBATO. Dopo un riavvio torna nel garage indicato in `Config.Database.restoreGarage`.

### Posso modificare lo script?

Puoi modificare solo `config.lua`. Lo script è sotto escrow, quindi gli altri file non vanno modificati.

Gli script open source possono essere modificati, ma vale sempre la regola di chi ha creato il software. Gli script open source non sono rivendibili in nessun caso.
