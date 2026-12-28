# Triage di un allarme di phishing — metodo di un analista SOC L1

> Nota: questo articolo descrive **il metodo** con cui analizzo un'email di phishing.
> L'esempio è inventato a scopo didattico. Non contiene risposte o soluzioni di
> esercizi o piattaforme di addestramento.

## Perché il triage conta

Un analista di primo livello (L1) in un Security Operations Center riceve ogni
giorno decine di allarmi. Il suo compito non è "risolvere l'incidente", ma
**classificare** in fretta e bene: questo allarme è una minaccia reale (vero
positivo) o un falso allarme (falso positivo)? E se è reale, qualcuno ne è stato
colpito?

Chiudere come falso positivo una minaccia vera è l'errore più costoso: l'attacco
prosegue indisturbato. Per questo il triage segue un metodo, non l'istinto.

## Esempio (fittizio): avviso di consegna mancata

Immaginiamo un allarme generato da un'email in arrivo:

- **Mittente:** `supporto@corriere-spedizioni[.]biz`
- **Oggetto:** "Consegna fallita — conferma i tuoi dati entro 24 ore"
- **Corpo:** "Gentile cliente, non siamo riusciti a consegnare il pacco.
  Conferma l'indirizzo: hxxp://short[.]link/abc123"
- **Allegato:** nessuno

## I passi dell'analisi

### 1. Leggere il mittente, non il nome visualizzato
Il nome mostrato può essere qualsiasi cosa. Conta il dominio dopo la `@`. Un
brand reale usa il proprio dominio ufficiale; un dominio generico, storpiato
(`micros0ft.com`) o con estensioni insolite (`.biz`, `.top`) è un segnale.

### 2. Valutare il tono del messaggio
Il phishing fa leva sull'emotività: **urgenza** ("entro 24 ore"), **minaccia**
("il pacco sarà restituito"), **saluto generico** ("Gentile cliente" invece del
nome). Più leve sommate, più il sospetto cresce.

### 3. Smascherare i link
Il testo di un link e la sua vera destinazione possono differire. Gli
**accorciatori** (bit.ly, short.link) nascondono l'URL finale e vanno trattati
con cautela: un servizio legittimo raramente li usa per comunicazioni ufficiali.
Si controlla la destinazione reale senza cliccare.

### 4. Pesare la threat intelligence, senza farsene schiavi
Interrogare servizi di reputazione (tipo VirusTotal) aiuta, ma con un principio:
un verdetto **"malevolo" conferma** la minaccia; un verdetto **"pulito" non
scagiona**. Le campagne nuove risultano pulite solo perché nessuno le ha ancora
segnalate (falso negativo). La decisione finale pesa il **contesto**, non un
singolo strumento.

### 5. Verificare l'impatto nei log
Dire "è phishing" descrive *cosa* è l'email; i log di **proxy e firewall** dicono
*se ha fatto danni*. Si cerca l'URL o il dominio tra le connessioni in uscita:
- un host interno ha tentato di raggiungerlo?
- la connessione è stata **consentita** (possibile compromesso) o **bloccata**
  (minaccia sventata)?
- quando, rispetto all'arrivo dell'email?

### 6. Distinguere indicatori e vittime
Un errore comune da evitare: l'host interno che ha cliccato **non** è un
indicatore d'attacco, è una **vittima**. Gli IOC appartengono all'attaccante
(mittente, URL, IP del sito malevolo); l'host colpito si segnala a parte, per la
bonifica e la formazione dell'utente.

## La struttura di un buon report

| Sezione | Contenuto |
|---|---|
| Sintesi | Cosa è successo e verdetto, in due righe |
| Motivo dell'escalation | Perché è una minaccia reale |
| Prove | Riga di log, orari, host coinvolti |
| Verdetto | Vero/falso positivo, con motivazione |
| Indicatori (IOC) | In forma disattivata: `hxxp://`, `dominio[.]com` |
| Impatto | Chi è stato colpito, consentito o bloccato |
| Azioni consigliate | Blocco, quarantena, formazione utente |

## Cosa ho imparato

- Il verdetto nasce dalla **somma degli indicatori**, non da un singolo indizio.
- La reputazione "pulita" non chiude un caso: può solo essere in ritardo.
- Il valore dell'analista sta nel collegare email, log e tempi in una storia
  coerente, e nel distinguere chi attacca da chi è stato colpito.

---
*Appunti di studio sul triage degli allarmi SOC. Metodo generale; nessun dato di
esercizi reali.*
