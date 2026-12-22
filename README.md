# Qwen4 35B A3B con llama.cpp su Google Colab

[![Apri in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ak1r4Yuk1/qwen4-35b-a3b-llamacpp-colab/blob/main/Qwen4_35B_A3B_llamacpp_API.ipynb)

Questo progetto avvia **Qwen4 35B A3B** in formato GGUF su una GPU di Google Colab e rende il modello accessibile tramite un'API HTTP compatibile con il formato OpenAI, utile per collegare applicazioni e client che supportano tale API.

## Come funziona

Il notebook automatizza questi passaggi:

1. Installa gli strumenti di compilazione e compila `llama.cpp` con supporto CUDA.
2. Scarica da Hugging Face i due shard GGUF del modello.
3. Avvia `llama-server` sulla porta 8081, con identificativo modello `qwen4`.
4. Crea un tunnel Cloudflare temporaneo e stampa l'URL pubblico dell'API, con base `/v1`.

L'endpoint è utilizzabile con client OpenAI-compatible. Per esempio, l'URL base è quello stampato dal notebook seguito da `/v1`; il modello da indicare nelle richieste è `qwen4`.

## Avvio

1. Premi **Apri in Colab** qui sopra.
2. In Colab scegli **Runtime → Change runtime type → T4 GPU** o un'altra GPU disponibile (il notebook originale indica A100; la disponibilità e la memoria variano).
3. Esegui le celle in ordine e attendi il completamento della compilazione e del download.
4. Copia l'URL `API Base URL` stampato dalla cella di avvio e usalo nel tuo client.

Notebook: [`Qwen4_35B_A3B_llamacpp_API.ipynb`](Qwen4_35B_A3B_llamacpp_API.ipynb).

## Requisiti e note

- Un account Google con accesso a Colab e una sessione GPU. I runtime gratuiti possono non avere memoria GPU sufficiente e possono essere terminati o limitati da Google.
- Spazio e tempo per compilare `llama.cpp` e scaricare il modello; il modello è distribuito in più shard.
- L'URL Cloudflare Quick Tunnel è temporaneo e cambia a ogni avvio. Il runtime Colab e l'API smettono di funzionare quando la sessione termina.
- **Sicurezza:** il tunnel espone l'API senza autenticazione. Chiunque conosca l'URL può inviare richieste e consumare risorse della sessione. Non usarlo con dati sensibili; interrompi il server e il tunnel quando hai finito e non pubblicare l'URL.
- L'uso di Colab, Cloudflare, Hugging Face e dei pesi del modello è soggetto ai rispettivi termini e licenze.
