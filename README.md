<h1 align="center">🦀 aw-cli-rs</h1>

<p align="center">
  Cerca e guarda gli episodi anime di <b>AnimeWorld</b> direttamente dal terminale.<br>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/fzf-required-blue?style=for-the-badge" alt="fzf" />
  <img src="https://img.shields.io/badge/VLC-required-F38020?style=for-the-badge&logo=vlcmediaplayer&logoColor=white" alt="VLC" />
</p>

---

> [!WARNING]
> Il programma non è più in manutenzione e potrebbe non funzionare correttamente.

## 🎬 Demo

https://github.com/user-attachments/assets/ad8c1666-b63b-42b1-91db-5dcbe9c5e8b9

https://github.com/user-attachments/assets/d7b16732-6c32-47ac-9f63-2dc9c6451615

## 📦 Requisiti

L'app per funzionare ha bisogno di **fzf** (selezione interattiva) e **VLC** (riproduzione).

**Windows** (consigliato con `winget`):

```powershell
winget install VideoLAN.VLC
winget install fzf
```

**Linux**: installali con il gestore di pacchetti della tua distribuzione, ad esempio su Arch:

```sh
sudo pacman -S fzf vlc
```

## 🚀 Avvio

Serve la [toolchain Rust](https://rustup.rs/):

```sh
git clone https://github.com/DrollestSvaz/aw-cli-rs.git
cd aw-cli-rs
cargo run --release
```

## 🛠️ Come è fatto

| Aspetto | Dettaglio |
| --- | --- |
| Architettura | Macchina a stati |
| Richieste HTTP | `reqwest` |
| Scraping | `scraper` |
| Runtime asincrono | `tokio` |
| Output colorato | `colored` |
| Selezione | `fzf` come processo esterno |
