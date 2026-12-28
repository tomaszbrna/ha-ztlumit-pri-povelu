# Ztlumit hudbu při povelu

🇨🇿 [Česky](#česky) · 🇬🇧 [English](#english)

# Česky

Hraje hudba a hlasový asistent ti nerozumí? Tahle šablona ji ztlumí, jakmile začne poslouchat, a po domluvení vrátí původní hlasitost.

## Co umí

- ztlumí jeden nebo víc reproduktorů, třeba i televizi
- sáhne jen na to, co zrovna hraje
- každému vrátí jeho vlastní hlasitost
- když mezitím hlasitost změníš sám, nechá ji být
- na přání zůstane potichu i během odpovědi

## Instalace

Ťukni na tlačítko, potvrď import a z šablony vytvoř automatizaci:

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-ztlumit-pri-povelu%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fztlumit-pri-povelu.yaml)

Nebo v HA otevři **Nastavení → Automatizace a scény → Šablony → Importovat šablonu** a vlož adresu souboru ze složky [`blueprints`](blueprints).

## Nastavení

Vyber hlasového asistenta a reproduktory, které stojí v jeho doslechu. Pro každého asistenta vytvoř jednu automatizaci.

Napsáno pro Home Assistant 2026.12, na starších verzích nevyzkoušeno.

## Licence

MIT. Vzniklo pro osobní použití s pomocí AI (Claude).

# English

**Duck music for voice commands.** Music playing and your voice assistant cannot hear you? This blueprint lowers it as soon as the assistant starts listening and restores the volume when you finish speaking.

## Features

- lowers one or more speakers, or a TV
- touches only what is playing
- restores each player's own volume
- leaves the volume alone if you change it in the meantime
- can stay low during the answer too

## Installation

Click the button, confirm the import and create an automation from the blueprint:

[![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftomaszbrna%2Fha-ztlumit-pri-povelu%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftomaszbrna%2Fztlumit-pri-povelu.yaml)

Or open **Settings → Automations & scenes → Blueprints → Import blueprint** and paste the address of the file from [`blueprints`](blueprints).

## Setup

Choose the voice assistant and the players within its earshot. Create one automation per assistant.

Written for Home Assistant 2026.12, not tested on older versions.

## Licence

MIT. Made for personal use with the help of AI (Claude).
