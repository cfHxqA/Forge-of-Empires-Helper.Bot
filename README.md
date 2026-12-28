<a id="top"></a>

# ![Forge of Empires Helper.Bot](docs/gallery/cover.png)

<p align="center">
  <strong>Helper</strong> <code>4.2.0.0</code> &nbsp; · &nbsp;
  <strong>.NET</strong> <code>10</code> &nbsp; · &nbsp;
  <strong>Interface</strong> 19 languages
</p>

<p align="center">
  <a href="#features">Features</a> &nbsp; · &nbsp;
  <a href="#gallery">Gallery</a> &nbsp; · &nbsp;
  <a href="#setup">Setup</a> &nbsp; · &nbsp;
  <a href="#troubleshooting">Troubleshooting</a> &nbsp; · &nbsp;
  <a href="#license">License</a>
</p>

**Forge of Empires Helper.Bot** is an unofficial browser overlay for city management, goods trading, Forge Point contributions and guild battles. Open the golden gate to collect productions, watch your tavern, post market offers, scan for snipes, run expedition encounters and fight in Guild Battlegrounds.

> [!WARNING]
> This helper is not affiliated with InnoGames. Automation violates the [Forge of Empires game rules, section 6](https://support.innogames.com/kb/ForgeOfEmpires/en_DK/98) and can lead to your account being banned. You use it at your own risk. The screenshots use simulated game data.

## Features

### City and tavern

| Helper | What you can do |
| --- | --- |
| **Overview** | See ready productions, hidden rewards, occupied tavern seats, expedition attempts, map and encounter in one panel. |
| **Collect productions** | Compare finished, collectible and blocked buildings, collect eligible productions and review skipped buildings, including Forge Point and resource limits. |
| **Hidden rewards** | Compare total, available and visible rewards by location (shore, water, nature, open space, road, wide road) and follow confirmed pickups. |
| **Friends Tavern** | Collect silver from a threshold of 1–100% occupancy, visit friends with free seats, and optionally buy attacker or defender boosts automatically. |

Production and reward collection run **Manual**, **When available** (checks local game data every second) or **On a timer**. These helpers wait for each other and for pending game actions. City helpers work only in your main city, outside reconstruction mode.

### Market

The market opens in your main city once trading is unlocked in your game. It guides you through five steps:

1. **Ages:** Pick the source age and request goods from the age before or after it. The helper suggests the side with more player demand.
2. **Visibility:** Offer to everyone or to your guild only.
3. **Give:** Choose one good. Tiles show your stock, sellers and the quantities offered and wanted.
4. **Receive:** Choose one good in return. **Other good** lets you search beyond the suggested age.
5. **Review:** Check stock and balances, set the number of identical offers or press **Max**, then create them.

Each offer gives 500 units. The default rate asks for 250 units of the higher age or 1,000 of the lower age, and you can multiply or divide by 0.5 to 2. Offers are posted one at a time, and **Stop** takes effect after the current request.

### Auto-Snipe

- Scan neighbors, friends and guild members for Forge Point contributions.
- Set the maximum FP per building level, a minimum return of 0–500% and a scan interval of 15–480 minutes.
- Use **Preview only** to check matches first, then scan and contribute once or automatically.
- Optionally use FP packages from your inventory.

### Guild Expedition

- Follow the selected trial, current map, encounter and remaining attempts.
- Choose an army with a minimum health, set up to **30 retries** after a defeat and run auto-battles.
- Use **Instant attack** and **Instant collect** to speed up a run.
- Set a medal reserve. Extra attempts are bought only if they do not dip into it.
- Collect relics, open reward chests and move to the next unlocked map. The run stops when attempts run out, the retry limit is reached or the next map is locked.

### Guild Battlegrounds

- **Prepare in the city:** Choose your army, limits and trial level in your main city. Sectors, mode switching and **Start** unlock on the battleground map.
- **Trial level:** The **Trial** tile shows the current and scheduled level. Your preset is chosen on first entry. Later changes take effect at midnight server time.
- **Sector map:** See owners, progress, victory points and attrition chance. Filter by all, available, attack, defend, our sectors, Target or Stop.
- **Manual mode:** Queue sectors in order, remove single entries or stop the whole queue.
- **Autonomous mode:** Set limits for attrition level, attrition chance and sector progress. Sectors with a **Target** marker take turns. Without a playable marked sector, the helper stays on one eligible sector. **Stop** sectors are never attacked or defended.
- **Target markers only:** Restrict autonomous mode to marked sectors.
- **Countdowns:** A sector becomes playable as soon as its lock timer has run out.
- **Boost mode:** Skips delays, ignores minimum health and replenishes the selected army below your minimum of 1–8 active units. **Shorten requests** also reduces confirmation requests.

> [!CAUTION]
> Boost mode can significantly increase the risk of detection, and wounded units may be lost.

Expedition and Battlegrounds armies hold **1–8 units**. The attacking army is checked before battles, but fights change it and can cost units.

### Controls, notifications and log

| Control | Action |
| --- | --- |
| Golden gate or <kbd>Alt</kbd> + <kbd>R</kbd> | Open or close the panel. Drag the gate or title bar to move it. |
| Header chevron / <kbd>Esc</kbd> | Collapse or expand the panel / close it. |
| **Bell** | Turn notifications on or off. |
| **Settings** | Choose a language or automatic detection, set the Battlegrounds shortcut, export or import settings and show the changes. |
| **Log** | Filter entries by result and helper, page through them or clear the current world’s history. |
| **Debug** | Record errors and export a log for bug reports. |
| **Info** | Check game version, server, world and script version. |

Preferences and the log are stored in your browser separately for each world. If log storage is unavailable, new events stay in the current tab.

**Languages:** Czech, Danish, Dutch, English, Finnish, French, German, Greek, Hungarian, Italian, Norwegian, Polish, Portuguese, Romanian, Russian, Slovak, Spanish, Swedish and Turkish.

## Gallery

Select a screenshot to see it at full size. The examples use the English interface in Chromium with local demo data and some may show an earlier version.

| Overview | Production collection |
| --- | --- |
| <a href="docs/gallery/overview.png"><img width="402" src="docs/gallery/overview.png" alt="Overview panel"></a> | <a href="docs/gallery/production.png"><img width="402" src="docs/gallery/production.png" alt="Production collection panel"></a> |
| **Hidden rewards** | **Friends Tavern** |
| <a href="docs/gallery/rewards.png"><img width="402" src="docs/gallery/rewards.png" alt="Hidden rewards panel"></a> | <a href="docs/gallery/tavern.png"><img width="402" src="docs/gallery/tavern.png" alt="Friends Tavern panel"></a> |
| **Battlegrounds · Manual** | **Battlegrounds · Autonomous** |
| <a href="docs/gallery/battlegrounds.png"><img width="402" src="docs/gallery/battlegrounds.png" alt="Battlegrounds sector list"></a> | <a href="docs/gallery/autonomous.png"><img width="402" src="docs/gallery/autonomous.png" alt="Battlegrounds autonomous mode"></a> |
| **Market · Ages** | **Market · Review** |
| <a href="docs/gallery/market.png"><img width="402" src="docs/gallery/market.png" alt="Market age selection"></a> | <a href="docs/gallery/market-review.png"><img width="402" src="docs/gallery/market-review.png" alt="Market offer review"></a> |
| **Battlegrounds · In the city** | **Battlegrounds · Trial level** |
| <a href="docs/gallery/battlegrounds-city.png"><img width="402" src="docs/gallery/battlegrounds-city.png" alt="Battlegrounds preparation in the city"></a> | <a href="docs/gallery/battlegrounds-trial.png"><img width="402" src="docs/gallery/battlegrounds-trial.png" alt="Battlegrounds trial level selection"></a> |
| **Guild Expedition** | **Activity log** |
| <a href="docs/gallery/expedition.png"><img width="402" src="docs/gallery/expedition.png" alt="Expedition army selection"></a> | <a href="docs/gallery/log.png"><img width="402" src="docs/gallery/log.png" alt="Activity log"></a> |
| **Settings** | |
| <a href="docs/gallery/settings.png"><img width="402" src="docs/gallery/settings.png" alt="Settings panel"></a> | |

## Setup

The [desktop ZIP](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/raw/main/FoE-Helper.Bot.zip) and its [changelog](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/blob/main/CHANGELOG.md) belong to the desktop distribution. If your extracted folder contains `BotNix.ClientApp.dll`, open a terminal there and run:

```sh
dotnet BotNix.ClientApp.dll
```

Older desktop documentation mentions Guild vs. Guild (GvG) attacks. The browser build has panels for Guild Battlegrounds and Guild Expedition, with no GvG panel.

## Troubleshooting

For an [issue report](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/issues), include the affected helper, world, versions from **Info**, steps to reproduce and, if possible, the exported debug log. The log can contain player names and game data, so check it and remove account details and keys before sharing.

## License

This independent project is unaffiliated with InnoGames. The [repository license](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/blob/main/LICENSE.md) is [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/).

[Back to top](#top)
