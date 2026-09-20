Applicazione desktop (UI Tkinter) che legge i compiti da **ClasseViva**, genera un
**piano di studio** con Gemini e lo sincronizza su **Google Calendar**, incluse
le **agende giornaliere** ("cosa devo fare *quel* giorno").

## Indice

| Pagina | Contenuto |
| --- | --- |
| [[Configurazione-Calendario]] | Come creare/collegare il calendario Google e trovare l'ID |
| [[Configurazione-OAuth2]] | Come creare il client OAuth2, autorizzare l'account e i test users |
| [[Configurazione-Gemini]] | Come ottenere e verificare la Gemini API Key |
| [[Configurazione-Ambiente]] | Struttura del file `.env` e setup da riga di comando (`setup.py`) |
| [[Utilizzo]] | Comandi dell'interfaccia ed esempi |

## Flusso di lavoro

1. Crea il client OAuth2 → [[Configurazione-OAuth2]]
2. Scegli o crea il calendario → [[Configurazione-Calendario]]
3. Ottieni la chiave Gemini → [[Configurazione-Gemini]]
4. (Facoltativo) lancia `python setup.py` oppure configura i file a mano → [[Configurazione-Ambiente]]
5. Avvia l'app: `python main.py`
6. Premi **Accedi con Google**, poi **Sincronizza ora**

## Requisiti

- Python 3.10+
- `pip install -r requirements.txt` (`requests`; la UI usa `tkinter`, incluso con Python)

> **Privacy:** i file di configurazione (`credentials.json`, `key.api`,
> `token.json`) restano nella cartella `.env/` locale e non vengono mai inviati
> a ClasseViva o a terzi (Gemini riceve solo dati di studio, mai dati anagrafici).