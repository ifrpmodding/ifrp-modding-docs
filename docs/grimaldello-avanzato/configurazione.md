# Configurazione

Tutte le impostazioni sono nel file `config.lua`. Dopo ogni modifica riavvia la risorsa.

### Impostazioni generali

| Valore | Predefinito | Significato |
| -------------------------- | ---------------------- | ----------------------------------------------------------------- |
| `Config.BreakChance` | `50` | Probabilità (0-100) che il grimaldello si rompa dopo un tentativo fallito |
| `Config.ConsumeOnSuccess` | `true` | Il grimaldello viene consumato dopo uno scasso riuscito |
| `Config.ServerMaxDistance` | `8.0` | Distanza massima (metri) tra giocatore e veicolo controllata dal server |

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

### Valori fissi nel codice

Questi valori non si cambiano da `config.lua`:

* Distanza massima dal veicolo: 3 metri.
* Minigioco: difficoltà `easy`, `easy`, `medium` con i tasti W, A, S e D.
* Barra di progresso: 7,5 secondi.
* Chiave: viene data come oggetto `keys` con la targa nei metadata, tramite `ox_inventory`.
* Segnalazione alla polizia: sempre attiva tramite `lb-tablet`, lavoro `police`, codice `10-90`, priorità alta, durata 60 secondi, zona spostata di circa 40 metri e raggio di 50 metri.
