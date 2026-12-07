# Configurazione

Tutte le impostazioni sono nel file `config.lua`. Dopo ogni modifica riavvia la risorsa.

### Impostazioni generali

`Config.Item` (predefinito grimaldello\_avanzato): nome dell'oggetto che serve per scassinare.

`Config.BreakChance` (50): probabilità che il grimaldello si rompa dopo un tentativo fallito.

`Config.ConsumeOnSuccess` (true): il grimaldello viene consumato dopo uno scasso riuscito.

`Config.Cooldown` (120): secondi di attesa prima del tentativo successivo.

`Config.MaxDistance` (3.0): distanza massima dal veicolo per iniziare lo scasso, in metri.

`Config.ServerMaxDistance` (8.0): distanza massima controllata dal server, in metri.

`Config.ProgressDuration` (7500): durata della barra di progresso, in millisecondi.

### Minigioco

`Config.Minigame` (easy, easy, medium): difficoltà dei round del minigioco.

`Config.MinigameKeys` (w, a, s, d): tasti usati nel minigioco.

### Database veicoli

`Config.Database` indica dove leggere e scrivere i veicoli: table (owned\_vehicles), plateColumn (plate), stateColumn (stored), stateOutValue (0), garageColumn (garage), stolenGarage (RUBATO), restoreGarage (1), blockImpound (true). Se il tuo database usa nomi diversi, cambia questi valori.

### Chiavi

`Config.Keys` decide come viene creata la chiave dopo lo scasso: ox\_inventory (chiave come oggetto keys con la targa nei metadata), event (scatena `Config.Keys.event` con source e plate), none (nessuna chiave).

### Segnalazione alla polizia

`Config.Dispatch` gestisce la segnalazione: enabled (true), mode (lb-tablet, oppure event o none), job (police), code (10-90), priority (high), title (Furto di veicolo in corso), time (60), offset (40 metri, spostamento casuale della zona), radius (50.0 metri, raggio della zona). Con `mode` = `'event'` viene scatenato `Config.Dispatch.event` con (plate, coords).
