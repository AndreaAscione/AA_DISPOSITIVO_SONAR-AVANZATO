# AA_DISPOSITIVO_SONAR-AVANZATO

Dispositivo per misurare la distanza da un oggetto con un sensore a ultrasuoni, compensando il calcolo in base alla temperatura dell'aria rilevata da un DS18B20. Il sistema è basato su una scheda ESP32-C3 e mostra temperatura e distanza su un LCD 16x2 con interfaccia I2C.

> **Stato del progetto:** specifica iniziale. Lo schema allegato è un riferimento basato su un HC-SR04 e su una scheda ESP32-C3 con i GPIO indicati qui sotto. Verificare il modello e il pinout effettivi dei moduli e della scheda prima di alimentare il circuito. L'HY-SRF05 può avere collegamenti o modalità d'uso differenti.

## Funzionamento

1. L'ESP32-C3 legge la temperatura dell'aria dal DS18B20.
2. Calcola una stima della velocità del suono con `c = 331,3 + 0,606 × T` m/s, dove `T` è la temperatura in °C.
3. Invia un impulso TRIG al sonar e misura la durata dell'impulso ECHO, cioè il tempo di andata e ritorno dell'onda.
4. Calcola la distanza con `d = c × t / 2`, dove `t` è il tempo ECHO in secondi. La divisione per due tiene conto del percorso di andata e ritorno.
5. Mostra temperatura e distanza sul display. Se la temperatura non è disponibile o non arriva un'eco entro il timeout, segnala l'errore invece di presentare una misura non valida.

Il sensore di temperatura non misura la distanza: permette di correggere la velocità del suono usata dal sonar. Senza questa correzione il sistema può comunque misurare, ma usa una velocità nominale e la precisione varia al variare della temperatura. La formula è un'approssimazione; umidità, caratteristiche dell'oggetto e del sensore influiscono anch'esse sul risultato.

## Componenti previsti

- Scheda di sviluppo ESP32-C3
- Sensore di temperatura DS18B20
- Sonar HC-SR04 (riferimento dello schema; verificare la compatibilità prima di sostituirlo con HY-SRF05)
- Display LCD 16x2 con adattatore I2C
- Resistenza da 4,7 kΩ per il pull-up del bus OneWire
- Partitore per l'uscita ECHO del sonar (10 kΩ e 20 kΩ nello schema)
- Traslatore di livello I2C bidirezionale per il display alimentato a 5 V
- LED di errore e resistenza in serie da 220–330 Ω
- Breadboard, cavetti e alimentazione USB adatta alla scheda

## Collegamenti di riferimento

| Modulo/segnale | ESP32-C3 / alimentazione | Note |
|---|---|---|
| DS18B20 VDD | 3V3 | Verificare il pinout del proprio contenitore/modulo |
| DS18B20 GND | GND | Massa comune |
| DS18B20 DQ | GPIO4 | Pull-up da 4,7 kΩ tra DQ e 3V3 |
| HC-SR04 VCC | 5V | Non alimentare il modulo da un GPIO |
| HC-SR04 GND | GND | Massa comune con ESP32-C3 |
| HC-SR04 TRIG | GPIO5 | Collegamento di riferimento; verificare i livelli logici del modulo |
| HC-SR04 ECHO | GPIO6 tramite partitore | Il partitore riduce il segnale a 5 V a circa 3,3 V |
| LCD SDA/SCL | GPIO scelti per I2C, tramite traslatore | I GPIO SDA/SCL dipendono dalla scheda; non applicare 5 V ai GPIO |
| LED di errore | GPIO1 tramite resistenza | Il LED si accende quando il programma rileva un errore |

Tutte le masse devono essere collegate insieme. Non collegare direttamente l'uscita ECHO a un GPIO ESP32-C3: molti moduli HC-SR04 la portano a 5 V, mentre i GPIO della scheda sono a 3,3 V. Lo schema mostra un partitore con 10 kΩ in serie dal segnale ECHO e 20 kΩ verso GND; il nodo centrale va al GPIO6. Per il display, alimentare il backpack come richiesto dal suo modello e usare un traslatore di livello se il bus I2C è a 5 V.

I pin GPIO disponibili e le funzioni di avvio variano tra le schede ESP32-C3. Confermare GPIO4, GPIO5, GPIO6, GPIO1 e i pin I2C sul pinout della propria scheda; assegnare SDA e SCL a GPIO liberi supportati dalla scheda.

## Struttura software prevista

La programmazione sarà modulare, con responsabilità separate:

- **Temperatura**: inizializzazione OneWire/DS18B20, lettura e controllo del sensore.
- **Sonar**: generazione del trigger, misura dell'eco con timeout e restituzione del tempo di volo.
- **Calcolo**: conversione della temperatura in velocità del suono e calcolo della distanza.
- **Display**: visualizzazione delle misure e dei messaggi di errore.
- **Programma principale**: coordinamento delle letture, gestione LED e ripetizione del ciclo di misura.

Le letture dei singoli sensori andranno verificate separatamente prima dell'integrazione. Il LED indica un errore di lettura rilevato dal programma; l'assenza di un'eco non permette sempre di distinguere un sensore scollegato da un bersaglio fuori portata o da un'eco mancata.

## Schema

Lo schema di collegamento separato è disponibile in [`schema-circuitale.svg`](schema-circuitale.svg). È uno schema di riferimento, non sostituisce i datasheet dei moduli né il pinout della specifica scheda acquistata.
