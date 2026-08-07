# Pluviometro-LoRa
> Creazione di un sistema di monitoraggio pluviometrico IoT su protocollo LoRaWan e Architettura Serverless AWS

1. Introduzione
2. Specifiche tecniche dei componenti
3. Flusso dei dati
4. Architettura del sistema
5. Sfide Tecniche
6. Conclusioni


## Introduzione
Il sistema descrive l'implementazione di una pipeline dati completa, dal rilevamento fisico delle precipitazioni alla persistenza dei dati elaborati

| Componente | Tecnologia/Modello | Ruolo |
| :--- | :--- | :--- |
| **Sensore** | Rain Collector 6466M | Rilevazione delle precipitazioni |
| **Nodo LoRa** | HummBox Pulse | Trasmissione dati a lungo raggio |
| **Gateway LoRa** | Laird Sentrius RG1XX | Ricezione pacchetti e invio al TTN |
| **Network Server** | The Things Network (TTN) | Decodifica dei pacchetti e instradamento |
| **Cloud Gateway** | AWS API Gateway | Endpoint per integrazione del WebHook |
| **Calcolo** | AWS Lambda | Elaborazione dei dati |
| **Database** | AWS DynamoDB | Archiviazione NoSQL scalabile |

## Specifiche tecniche dei componenti
### Sensore Pluviometrico
Il sensore utilizzato è un **Rain Collector 6466M** della **Davis Instruments**.

Presenta un cucchiaio basculante (tipping spoon) che si rovescia dopo aver accumulato abbastanza acqua, sotto il cucchiaio è presente un piccolo magnete permanente.

La lettera M nel nome sta ad indicare che è calibrato per unità metriche, il cucchiaio si rovescia ogni 0.2mm d'acqua, il **Rain Collector 6466** è invece calibrato per le unità imperiali, il cucchiaio si rovescia dopo 0.01 pollici, cioè 0.254mm

Ogni volta che il cucchiaio viene rovesciato il magnete si avvicina molto a due lamelle metalliche contenute nel **Reed Switch**.

Le due lamelle solitamente non si toccano, simulando un circuito aperto, ma la forza del magnete le mette brevemente in contatto, chiudendo così il circuito.

Viene utilizzato un Reed Switch per contare le volte che il cucchiaio si svuota in quanto le componenti meccaniche sono completamente separate da quelle elettriche, permettendo un isolamento dei contatti dall'umidità che potrebbe causare ruggine.

I dati vengono trasmessi attraverso un cavo lungo 12 metri con connettore M12, per garantire resistenza alla pioggia e alla polvere.

### HummBox
È stata utilizzata una **HummBox Pulse** della **GreenCytyZen**

La HummBox è un'unità di ricezione e trasmissione di dati basata sul protocollo LoRaWAN.

Presenta due porte M12 e un ingresso per l'antenna di trasmissione.

Viene alimentato da una batteria interna, con una durata garantita che va dai 5 ai 10 anni, a seconda dal numero di trasmissioni giornaliere e la distanza dal Gateway

### Gateway LoRa

Il gateway utilizzato è il **Sentrius RG1XX** della **Laird**.

È un gateway progettato per garantire scalabilità, sicurezza e facilità di integrazione in sistemi IoT.

Il suo compito è instradare i pacchetti che riceve in frequenza verso il TTN, viene infatti collegato ad un Router mediante **Ethernet** (Modalità utilizzata nel progetto) o mediante **WiFi**, in quanto il gateway dispone di un modulo WiFi integrato.

Per la sua configurazione si accede al portale `https://rg1xx??????.local`, al posto dei punti interrogativi vanno inseriti gli ultimi 6 caratteri del MAC Address del gateway.

Continuando è necessario impostare un **Packet Forwarder**, l'interfaccia ci fornisce:
| **Nome** | **Uso** |
| :--- | :--- |
| Semtech | Instradamento UDP |
| Loriot | Per infrastrutture Loriot |
| TTN | Veniva utilizzato per il TTN, ora è deprecato |
| MQTT | Per infrastrutture MQTT |

Viene utilizzato il `Semtech`, impostando il Network Server Address a `eu1.cloud.thethings.network` con Port Up e Port Down `1700`

Inizialmente il sistema non prevedeva l'uso di un Gateway proprio, ma puntava a sfruttarne uno già presente, visti i problemi riscontrati e che sono discussi in seguito si è deciso di implementarlo nel sistema.

## Flusso dei dati
```mermaid
sequenceDiagram
  autonumber
  participant S as Sensore Pluviometrico
  participant H as HummBox
  participant G as Gateway
  participant T as The Things Network
  participant AWS as AWS (API/Lambda)
  participant DB as DynamoDB

  Note over S, H: Livello Fisico
  S->>H: Impulso elettrico (0.2mm)
  H->>H: Aggregazione dati

  Note over H, G: Livello DataLink
  H->>G: Uplink LoRaWAN (RF)

  Note over G, T: Livello Network
  G->>T: Instradamento
    
  Note over T, AWS: Cloud Ingestion
  T->>AWS: Webhook JSON (HTTPS)

  activate AWS
  Note over AWS: Decoding & Parsing
  AWS->>DB: Inserimento dati
  
  activate DB
  DB-->>AWS: 200 OK
  deactivate DB
  deactivate AWS
```
## Architettura del sistema
### Livello Fisico
Il sensore pluviometrico viene connesso attraverso un connettore M12 alla HummBox.

La HummBox presenta un'antenna, usata per trasmettere il dato al primo Gateway disponibile.

Inizialmente questa infrastruttura si appoggiava a Gateway pubblici. L'architettura LoRaWAN consente a più gateway di ricevere le trasmissioni di uno stesso end device e di inoltrarle al network server, indipendentemente dal gateway specifico che ha ricevuto il pacchetto

Anche implementando un Gateway dedicato, non c'è il bisogno di specificare al protocollo LoRa da qualche Gateway instradare i pacchetti.

### The Things Network (TTN)
The Things Network è il portale che si occupa di ricevere, interpretare ed inoltrare i pacchetti.

Dopo essersi registrati è stata creata l'applicazione "Sensore Pluviometrico" ed è stato registrato l'end device scegliendo un ID.

Per la registrazione dell'end device è necessario impostare i seguenti parametri per riconoscere l'end device:

| Parametro | Struttura | Significato |
| :--- | :--- | :--- |
| **App EUI** | 8 byte esadecimali | Identifica in modo univoco l'applicazione |
| **Dev EUI** | 8 byte esadecimali | Identifica in modo univoco l'end device |
| **App Key** | 16 byte esadecimali | Chiave di sicurezza per crittografare i dati durante la trasmissione |

Altre configurazioni relative all'End Device comprendono:
* Frequency Plan: `Europe 863-870 MHz (SF9 for RX2)`
* LoRaWAN Version: `LoRaWAN Specification 1.0.2`
* Regional Parameters Version: `RP001 Regional Parameters 1.0.2`

È necessario inviare un messaggio in **downlink** per configurare la hummbox.

Il possibile messaggio da inviare in downlink ha la seguente struttura:

| Byte 0 | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Byte 5 | Byte 6 | Byte 7 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Message Code | Data | Data | Data | Collected Frequency | Power Management Value | Device Role | Sensor Set Index |

* **Message Code**: Codice che identifica il tipo di messaggio inviato in downlink, per un messaggio di configurazione prende valore `0x00`.
* **Data**: Parametri che vengono passati alla hummbox durante la configurazione, non rilevanti in questo caso.
* **Collected Frequency**: Frequenza con cui avvengono le misurazioni, per impostarla come due volte al giorno si assegna `0x02`
* **Power Management Value**: Potenza con cui avvengono gli invii dei pacchetti, il massimo è 14, cioè `0x0E`.
* **Device Role**: Ruolo che svolge il dispositivo, utile impostarlo per situazioni con più end device.
* **Sensor Set Index**: Parametro che caratterizza il tipo di pacchetto che la hummbox invia al TTN, il valore che viene assegnato è `0x37`

Il pacchetto inviato è quindi `00 01 01 00 02 0E 00 37`

Così facendo ogni pacchetto inviato dalla HummBox verrà visualizzato sul portale TTN sotto forma di file JSON.

Riceveremo diversi tipi di pacchetti di diverse lunghezze, nello specifico il payload del pacchetto contenente i dati della misurazione è composto da 4 byte:

| Byte 0 | Byte 1 | Byte 2 | Byte 3 |
| :--- | :--- | :--- | :--- |
| Tipo di pacchetto | Pioggia LSB (0.1 mm) | Pioggia MSB (0.1 mm) | Batteria (%) |

I pacchetti che contengono dati da salvare nel Database hanno il valore del Byte 0 pari a `0x10`.

Sono anche visualizzati i pacchetti con il valore del Byte 0 pari a `0x12`, questi corrispondono ad una misura manuale.

Nella sezione Payload Formatter di TTN è possibile scrivere il codice per interpretare il pacchetto appena viene ricevuto, il risultato di questa lettura viene collocato in un file JSON.

Questa configurazione applica una conversione di default, il valore immagazzinato di pioggia è dato da `numero_impulsi * 2`, misurato in 0.1mm.

Il contatore si resetta dopo ogni invio, vedremo in seguito come interpretare i dati.

Il linguaggio scelto per la scrittura del Payload Formatter è il JavaScript.

```javascript
// decodeUplink è la funzione preimpostata da TTN del payload formatter, il parametro input contiene i dati che vogliamo
function decodeUplink(input) {
  // salvo i dati in una variabile
  var bytes = input.bytes;
  
  //controllo per filtrare pacchetti di servizio
  if(bytes[0]!==0x10 && bytes[0]!=0x12){
    return { 
      data: { 
        key: "humm_diag", 
        type: "service_message", 
        header: bytes[0] 
      } 
    };
  }
  
  // calcolo del valore della pioggia misurata, applicando un bitshift al MSB
  var rain_misurata = bytes[1] | (bytes[2] << 8);
  
  // rain_misurata ha unità di misura [deci mm], voglio il valore in [mm]
  var rain_total = rain_misurata/10;

  // il payload formatter ritorna una struttura dati che sarà inoltrata tramite WebHook ad AWS
  return {
    data: {
      key: "humm",
      status: bytes[0],
      rain_mm: rain_total.toFixed(2), // arrotondamento a due cifre decimali
      battery_hex: bytes[3]
    }
  };
}
```

### AWS API Gateway
È un servizio PaaS (Platform as a Service) che consente la creazione, protezione e gestione di interfacce di programmazione verso endpoint backend diversificati.
Per questa applicazione è stato scelto il paradigma HTTP APIs, il flusso dei dati è il seguente:
| Fase | Descrizione |
| :--- | :--- |
| Preparazione dati | TTN genera un payload JSON dopo aver decodificato il payload |
| Invocazione WebHook | TTN esegue una richiesta `POST` verso l'URL pubblico esposto da AWS API Gateway |
| Validazione Dati | Ricevuta la richiesta HTTPS, API Gateway controlla la validità dei certificati SSL/TLS |
| BackEnd | Il dato viene elaborato dal servizio BackEnd |
| Acknowledge | API Gateway restituisce a TTN il codice di validazione `200`, confermando la ricezione | 

### AWS Lambda
È un servizio di calcolo Serverless, permette di eseguire del codice in seguito ad una chiamata, senza la necessità di dover gestire l'infrastruttura fisica di un server.

Il linguaggio di programmazione scelto è Python 3.14

```python
# import delle librerie necessarie
import json
import boto3
from boto3.dynamodb.conditions import Key
from datetime import datetime

# 
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('LettorePluviometro')

# definizione della funzione lambda_handler, standard di AWS Lambda
def lambda_handler(event, context):
    try:
        # le informazioni che ci servono sono contenute nella parte del json chiamata 'body'
        body = json.loads(event['body'])

        # estraggo il payload inoltrato da TTN dal body
        uplink_message = body.get('uplink_message', {})
        decoded = uplink_message.get('decoded_payload')

        # ulteriore controllo per pacchetti
        if not decoded or decoded.get('key') != 'humm' or (decoded.get('status') != 16 and decoded.get('status') != 18):
            print("Pacchetto scartato: Messaggio tecnico o chiave errata.")
            return {
                'statusCode': 200, # Rispondiamo 200 per non far riprovare TTN
                'body': json.dumps('Messaggio non applicativo ignorato')
            }

        # estraggo informazioni dal payload
        device_id = body['end_device_ids']['device_id']
        timestamp = body['received_at']

        rain_total = float(decoded.get('rain_mm') or 0)

        battery_hex = str(decoded.get('battery_hex') or 0)

        # interrogo il database per l'ultimo record salvato
        response = table.query(
            KeyConditionExpression=Key('dev_id').eq(device_id),
            ScanIndexForward=False,
            Limit=1
        )

        items = response.get('Items', [])

        # calcolo nuovo valore totale di pioggia
        if items:
            rain_total_vecchio = float(items[0]['rain_total'])
            rain_new = rain_total_vecchio + rain_total
        else:
            rain_new = rain_total
    
        # inserisco nel DB le informazioni
        table.put_item(
                Item={
                    'dev_id': device_id,
                    'timestamp': timestamp,
                    'rain_total': str(round(rain_new, 2)),
                    'rain_delta': str(round(rain_total, 2)),
                    'battery_hex': str(battery_hex),
                    'processed_at': str(datetime.now())
                }
            )
        return {
            # Successo
            'statusCode': 200,
            'body': json.dumps('Dato salvato con successo!')
        }
    except Exception as e:
        return {
            # Errore, statusCode 500 indica di non riprovare
            'statusCode': 500,
            'body': json.dumps(f"Errore interno: {str(e)}")
        }
```

### DynamoDB
È un servizio di storage NoSQL completamente gestito, interrogabile e facilmente scalabile.

Vengono impostate:
* Chiave di partizione: `dev_id`, cioè l'ID assegnato al dispositivo nel portale TTN
* Chiave di ordinamento: `timestamp`, cioè la data e l'ora di arrivo del dato, utile per ordinare i dati in ordine cronologico

## Sfide Tecniche
Il maggior problema durante lo sviluppo è stato causato dall'assenza di un Gateway dedicato.
Facendo affidamento ad un Gateway pubblico è sensibilmente più difficile la ricezione del messaggio da parte del Gateway, ci sono 3 parametri che descrivono la qualità del segnale dopo la trasmissione:
### Received Signal Strength Indicator (RSSI):
Indica la misura della potenza totale del segnale ricevuto dal Gateway.

Indice dei valori:
* Ottimo: da -30dBm a -70dBm
* Buono: da -70dBm a -90dBm
* Sufficiente: da -90dBm a -110dBm
* Critico: da -110dBm in poi

Il valore medio rilevato nelle misurazioni è -108.9dBm.

### Signal To Noise Ratio (SNR)
Indica il rapporto tra la potenza del segnale utile e il rumore di fondo.

Indice dei valori:
* Ottimo: superiore a +5dB
* Buono: tra +5dB e -10dB
* Limite: tra -10dB e -20dB
* Inutilizzabile: sotto i -20dB

Il valore medio rilevato nelle misurazioni è -16.15dB.

### Spreading Factor (SF)
Definisce il numero di variazioni di frequenza utilizzati per codificare ogni bit di informazione.

Indice dei valori:
* Ottimo: SF7 o SF8
* Medio: SF9 o SF10
* Limite: SF11 o SF12

Il valore medio rilevato nelle misurazioni è SF12

### Considerazioni
La HummBox deve potenziare molto il segnale trasmesso, questo comporta un aumento del consumo della batteria e la possibilità di pacchetti persi.

L'aumento del consumo della batteria potrebbe portare ad un reset del dispositivo, dai log ricavati durante le misure si nota un valore del parametro `f_cnt`, un contatore incrementale di sicurezza, che tende a tornare a 0 dopo del tempo. 

Associato a questo evento c'è anche il cambio del `DevAddr`, un identificativo univoco associato dinamicamente al sensore all'interno della rete LoRaWAN che conferma l'ipotesi di un reset.

Avendo riscontrato uno Spreading Factor pari a 12 troviamo che il segnale ha un **airtime** di circa 1.4s, per tutto questo tempo il chip radio presente nella HummBox richiede il massimo della potenza dalla batteria.

I dati raccolti suggeriscono l'ipotesi di un reset del dispositivo. Tale ipotesi è supportata dal ritorno a zero del parametro f_cnt e dalla variazione del DevAddr. Non è tuttavia possibile attribuire con certezza il reset al consumo energetico senza ulteriori misurazioni sulla tensione di alimentazione.

Una possibile conseguenza è la presenza di errori nella misura, in quanto il dato immagazzinato viene perso in seguito ad un reset del dispositivo.

La soluzione applicata è stata quella di configurare ed utilizzare un proprio Gateway LoRa, garantendo migliore stabilità del segnale e un minor consumo di batteria

## Conclusioni

Implementando all'interno del sistema il Gateway la coerenza dei dati è sicuramente migliorata, insieme all'uso della batteria e all'efficienza generale.

L'ambiente è facilmente scalabile, grazie all'uso di tecnologie come AWS e TTN, che permettono, qualora si volesse espandere il sistema di monitoraggio IoT, di aggiungere e gestire nuovi sensori senza impattare significativamente sulle prestazioni o la complessità gestionale.