<img src="logo.png" width="128" alt="Logo van Wayquill: een ganzenveer als kompasnaald">

# Wayquill

Je kompas voor **The Chronicle** op RepublicMC: rune-calculator, gulden-timer, kristallen,
Esfarr-scheuren en tl-waypoints. Werkt alleen aan jouw kant en leest alleen wat je zelf al
op je scherm ziet. Puur informatief: de mod speelt niet voor je. Niet officieel van RepublicMC.

## Installeren

1. Installeer [Fabric](https://fabricmc.net/use/installer/) voor **Minecraft 26.3**.
2. Zet [Fabric API](https://modrinth.com/mod/fabric-api) in je `mods`-map.
3. Download `wayquill-<versie>.jar` bij **[Releases](https://github.com/Lars-zt5/Republicmc-Hulp-mod/releases)** en zet hem ook in `mods`.

Druk in het spel op **H** voor het menu.

## Wat hij doet

| | |
|---|---|
| **Overzicht** | Kingdom, rang, locatie, gulden en datum op één plek, plus de gulden-timer en de volgende kristal-respawn. |
| **Runes** | Kies de runes die je wilt maken en zie wat je nog mist. Wat je mist staat ook in je inventory en in kisten. Klik *Scan /honor* (of typ `/scanhonor`) om je wisdom, milestones en recepten in te lezen. |
| **Gulden-timer** | Telt af tot je volgende uurlijkse gulden. |
| **Kristallen** | Markeert kristallen die particles geven en toont wanneer ze terugkomen. |
| **Esfarr-scheuren** | Onthoudt welke kleur elke scheur vandaag heeft en zet met één klik een waypoint. |
| **Waypoints** | Bij `/kingdom tl` van een kingdomgenoot zie je zijn hoofd, naam en afstand op je scherm. |
| **Thema's** | Elk kingdom zijn eigen kleuren, wapen en lettertype. Volgt automatisch je kingdom, of kies zelf onder *Weergave*. |

Rechtsonder staat klein het Wayquill-logo zolang je op The Chronicle speelt. Met F1 verdwijnt
het samen met de rest van je scherm.

## Bijwerken

Komt er een nieuwe versie uit, dan zie je een melding in de chat. Klik op **[Nu bijwerken]**
(of typ `/rmcupdate`) en start Minecraft daarna opnieuw op.

## Instellingen en bestanden

Alles stel je in via het menu en wordt meteen bewaard in `.minecraft/config/wayquill/`:

- `config.json`: je instellingen (thema, kristallen, waypoints, scan-snelheid)
- `honor.json`: je honor uit de laatste scan, per account
- `runes.json`: de rune-recepten die de mod geleerd heeft

Iets kapot? Haal de map weg en start opnieuw: de mod begint dan schoon.

## Samen met andere mods

- **Wayquill Extra** bevat alles van Wayquill. Ze kunnen niet samen in `mods` staan.
- **KristalSearcher** doet hetzelfde als de kristallen hier. Kies er één.

---

Code: [MIT](LICENSE). Lettertypes: SIL Open Font License. De achtergronden zijn gemaakt met
de logo's en beschrijvingen die de kingdoms zelf openbaar hebben gezet.
