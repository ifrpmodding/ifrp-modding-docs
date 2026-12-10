# Configurazione

Tutte le impostazioni sono nel file `config.lua`. È l'unico file che puoi modificare. Dopo ogni modifica riavvia la risorsa.

### Impostazioni generali

| Valore | Predefinito | Significato |
| -------------------------- | ---------------------- | ----------------------------------------------------------------- |
| `Config.BreakChance` | `50` | Probabilità (0-100) che il grimaldello si rompa dopo un tentativo fallito |
| `Config.ConsumeOnSuccess` | `true` | Il grimaldello viene consumato dopo uno scasso riuscito |
| `Config.ServerMaxDistance` | `8.0` | Distanza massima (metri) tra giocatore e veicolo controllata dal server |

### Webhook Discord

| Valore | Predefinito | Significato |
| -------------------------- | ---------------------- | ----------------------------------------------------------------- |
| `Config.Webhook` | vuoto | URL del webhook Discord. Se vuoto, il webhook è disattivato |

Ad ogni scasso riuscito viene inviato un messaggio con targa, nome e ID del giocatore e coordinate.

### Segnalazione alla polizia

`Config.Dispatch.mode` decide come viene inviata la segnalazione:

| Valore | Significato |
| -------------------------- | ----------------------------------------------------------------- |
| `auto` | Usa `lb-tablet` se è avviato, altrimenti non segnala (predefinito) |
| `lb-tablet` | Usa `lb-tablet` |
| `event` | Chiama l'evento client `Config.Dispatch.event` con una tabella con `plate`, `coords`, `title`, `description`, `job`, `code`, `priority`, `time` e `radius` |
| `none` | Nessuna segnalazione |

| Valore | Predefinito | Significato |
| -------------------------- | ---------------------- | ----------------------------------------------------------------- |
| `Config.Dispatch.event` | `IFRP_grimaldelloavanzato:customDispatch` | Nome dell'evento usato con `mode` = `event` |
| `Config.Dispatch.job` | `police` | Lavoro che riceve la segnalazione |
| `Config.Dispatch.code` | `10-90` | Codice della chiamata |
| `Config.Dispatch.priority` | `high` | Priorità |
| `Config.Dispatch.title` | `Furto di veicolo in corso` | Titolo della chiamata |
| `Config.Dispatch.time` | `60` | Tempo di visualizzazione |
| `Config.Dispatch.offset` | `40` | Spostamento casuale della zona, in metri |
| `Config.Dispatch.radius` | `50.0` | Raggio della zona segnalata, in metri |

### Chiavi

`Config.Keys.mode` decide come viene creata la chiave dopo lo scasso:

| Valore | Significato |
| -------------------------- | ----------------------------------------------------------------- |
| `auto` | Usa IFRP_Chiavi se è avviato, altrimenti `ox_inventory` (predefinito) |
| `ifrp_chiavi` | Usa l'export `AddKeyToPlayerWithoutVehicle` di IFRP_Chiavi |
| `ox_inventory` | Oggetto `keys` con la targa nei metadata |
| `event` | Chiama l'evento server `Config.Keys.event` con `(source, plate)` |
| `none` | Nessuna chiave |

### Database veicoli

Se il tuo database usa nomi diversi, cambia questi valori.

| Valore | Predefinito | Significato |
| -------------------------- | ---------------------- | ----------------------------------------------------------------- |
| `Config.VehicleTable` | `owned_vehicles` | Tabella dei veicoli |
| `Config.StateColumn` | `stored` | Colonna dello stato del veicolo |
| `Config.StateOutValue` | `0` | Valore quando il veicolo è fuori dal garage |
| `Config.GarageColumn` | `garage` | Colonna del garage |
| `Config.StolenGarageName` | `RUBATO` | Garage in cui va il veicolo rubato |
| `Config.DefaultGarageName` | `1` | Garage in cui tornano i veicoli rubati dopo il riavvio |
| `Config.BlockImpound` | `true` | Blocca il veicolo rubato fino al riavvio del server |

### Valori fissi

Questi valori sono nel codice e non si cambiano da `config.lua`:

* Distanza per iniziare lo scasso: 3 metri.
* Minigioco: difficoltà `easy`, `easy`, `medium` con i tasti W, A, S e D.
* Barra di progresso: 7,5 secondi.
