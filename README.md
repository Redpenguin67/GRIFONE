<div align="center">

<img src="assets/logo.png" width="160" alt="GRIFONE">

# GRIFONE

![Versione](https://img.shields.io/badge/versione-1.7.1-c0392b) ![Sistemi](https://img.shields.io/badge/Solo_Linux-2c3e50) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--grifone__1.7.1__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/GRIFONE/releases/download/v1.7.1/rp-grifone_1.7.1_all.deb)

</div>

---

## 🎯 A cosa serve

**Il grifone, metà aquila e metà leone: occhio dall'alto e artigli sul bersaglio.**

## ✨ Che cosa fa

- 🪟 **Finestre interne:** Shell Comandi, Target Monitor, War Room, Planisfero, Firewall e Catena dei nodi si spostano e si ridimensionano; massimizzandone una le altre vanno a icona, e GRIFONE ricorda dove le avevi lasciate.
- 🎯 **Un bersaglio per tutto:** host o IP nella barra in alto; arriva alla shell (`$TARGET`), a `rp-target` e a T3MP3ST, e i comandi ancora sul bersaglio vecchio si possono rilanciare sul nuovo.
- 💻 **Shell sul bersaglio:** bash, zsh o fish a scelta, con ricerca nell'output, salvataggio su file, zoom e link cliccabili.
- 🗺️ **Rotta sulla mappa:** il planisfero di ARIANNA con il tour degli hop, una tessera con lo stato quando la finestra è piccola e la mappa viva quando è grande.
- 🔗 **Catena dei nodi:** ogni hop con luogo, provider e latenza; un clic lo evidenzia sulla mappa, il tasto destro lo usa come bersaglio o ne copia l'IP.
- 🧱 **Firewall dal vivo:** traffico in ingresso e in uscita in tempo reale, pacchetti bloccati dai log e contatori delle regole, in sola lettura.
- ⚔️ **War Room:** pannello del framework di red teaming T3MP3ST, installato su richiesta nella cartella dell'utente, con backend cloud (OpenRouter) o locale (Ollama).
- 📚 **Libreria di finestre:** terminali e pannelli sul bersaglio (whois, DNS, header HTTP…) creati al volo e salvati per riusarli.
- 🐧 **Red Penguin Software:** tema giorno/notte comune, chiavi API da IGLOO, esporta/importa dei parametri, Credits.

## Cosa serve

- Debian 13, LMDE 7 o derivate, con desktop grafico.
- **ARIANNA** (richiesta: mappa e catena dei nodi); le altre dipendenze (GTK 3, VTE, WebKitGTK, traceroute) le installa apt.
- Per T3MP3ST: connessione, circa 700 MB liberi, una chiave OpenRouter oppure un modello locale con Ollama.

## Installazione

```bash
sudo apt install ./rp-arianna_*_all.deb ./rp-grifone_*_all.deb
rp-grifone        # oppure: menu › Red Penguin Software › GRIFONE
```

Solo Linux: non esiste una versione per Windows.

## Uso lecito

Da usare solo su sistemi e reti propri o con l'autorizzazione scritta del titolare. All'avvio il disclaimer va accettato.

## ⬇️ Scarica

Versione **1.7.1** · 🐧 Solo Linux

| File | Che cos'è |
|---|---|
| [`rp-grifone_1.7.1_all.deb`](https://github.com/Redpenguin67/GRIFONE/releases/download/v1.7.1/rp-grifone_1.7.1_all.deb) | 📦 Pacchetto per Linux |
| [`GRIFONE_v1.7.1_Scheda.pdf`](https://github.com/Redpenguin67/GRIFONE/releases/download/v1.7.1/GRIFONE_v1.7.1_Scheda.pdf) | 📄 Scheda |
| [`GRIFONE_v1.7.1_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/GRIFONE/releases/download/v1.7.1/GRIFONE_v1.7.1_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`T3MP3ST_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/GRIFONE/releases/download/v1.7.1/T3MP3ST_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`GRIFONE_Credits.pdf`](https://github.com/Redpenguin67/GRIFONE/releases/download/v1.7.1/GRIFONE_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.7.1](https://github.com/Redpenguin67/GRIFONE/releases/tag/v1.7.1); la versione precedente è fra le [Release](https://github.com/Redpenguin67/GRIFONE/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-grifone_1.7.1_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin Software**, o con il comando `rp-grifone`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-grifone/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

**GRIFONE è solo per Linux:** non c'è un setup per Windows.

## 🔎 Impronte SHA-256

```
a0eedadcd3941e3320b9e47fa3491f22fa3a37f15d2a21a9e1b6bb5f7999fce0  rp-grifone_1.7.1_all.deb
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin Software](https://redpenguin67.github.io/)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
