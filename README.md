# Husky Pet

Un husky in pixel art che ti fa compagnia sul desktop. Scegli il pacchetto per il tuo sistema operativo:

- **Windows:** cartella `HuskyPet_Windows` — avvia `Avvia_Husky_Pet.bat`
- **Linux:** cartella `HuskyPet_Linux` — avvia `Avvia_Husky_Pet.sh`

## Funzionalità

- Husky animato in pixel art
- Giochi, azioni e accessori
- Aspetto personalizzabile
- Interazione con le finestre del desktop

## Windows

1. Scarica ed estrai il pacchetto Windows.
2. Fai doppio clic su `Avvia_Husky_Pet.bat`.
3. Al primo avvio, il launcher installa i pacchetti Python necessari.

## Linux

1. Scarica ed estrai il pacchetto Linux.
2. Avvia `./Avvia_Husky_Pet.sh`.
3. Al primo avvio, il launcher crea un ambiente Python locale e installa i pacchetti necessari.

È richiesto Python 3.10 o successivo. Il programma è pensato per X11; alcune funzioni legate alle finestre potrebbero essere limitate su Wayland. Su Ubuntu o Debian, se manca il supporto per gli ambienti virtuali, installalo con:

```bash
sudo apt install python3-venv
