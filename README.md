<a id="top"></a>

# ![Forge of Empires Helper.Bot](docs/gallery/cover.png)

<p align="center">
  <strong>Helper</strong> <code>4.0.0.0</code> &nbsp; · &nbsp;
  <strong>.NET</strong> <code>10</code> &nbsp; · &nbsp;
  <strong>Interface</strong> Multilingual
</p>

<p align="center">
  <a href="#features">Features</a> &nbsp; · &nbsp;
  <a href="#gallery">Gallery</a> &nbsp; · &nbsp;
  <a href="#setup">Setup</a> &nbsp; · &nbsp;
  <a href="#worlds-and-sessions">Worlds and sessions</a> &nbsp; · &nbsp;
  <a href="#troubleshooting">Troubleshooting</a> &nbsp; · &nbsp;
  <a href="#license">License</a>
</p>

**Forge of Empires Helper.Bot** is an unofficial browser overlay for city management and guild battles. Open the golden gate to check what you can collect, see how full your tavern is, and review your next expedition encounter. The same panel lets you queue sectors in Guild Battlegrounds.

> [!WARNING]
> The [Forge of Empires game rules, section 6](https://support.innogames.com/kb/ForgeOfEmpires/en_DK/98) prohibit bots and scripts, including automatic collection and tools that reduce manual clicks. Using this project on a game account can lead to a ban. The screenshots use simulated game data.

## Features

### City and tavern

| Helper | What you can do |
| --- | --- |
| **Overview** | See collectible productions, available hidden rewards, occupied tavern seats, expedition attempts, map, and encounter in one panel. The helper can detect an already open city without a click or page refresh. |
| **Collect productions** | Compare finished, collectible, and blocked buildings. Collect eligible productions and review each skipped building, including Forge Point and resource limits. |
| **Hidden rewards** | Compare total, available, and visible rewards. Find incidents on the shore, on water, in nature, on open ground, and on both road types. Track confirmed pickups as the run progresses. |
| **Friends Tavern** | Set a silver collection threshold from 1% to 100% occupancy. See how many seats that requires and independently enable visits to friends with free seats. |

Production and reward collection each have three modes. **Manual** runs on demand. **When available** checks local game data every second. **On a timer** checks at an interval from 10 seconds to 30 minutes. These helpers wait for each other and for pending game actions. Collection pauses outside your main city and in reconstruction mode.

### Guild Expedition

- Follow the selected trial, current map, encounter out of 16, and remaining attempts.
- Choose an army, set **0–2 retries** after a defeat, and run multi-wave auto-battles.
- Collect relics, open reward chests, and continue to the next unlocked map. The helper checks progress after each encounter and stops when attempts run out, the retry limit is reached, or the next map is locked.

### Guild Battlegrounds

- **Sector map** — Inspect ownership, guild progress, victory points, and attrition chance. Filter by availability, attack, defense, guild ownership, Target, or Stop.
- **Manual mode** — Queue sectors in order, remove individual entries, or stop the whole queue. Switching modes clears the queue.
- **Autonomous mode** — Set minimum and maximum attrition levels and chances. The helper skips sectors marked **Stop** and prioritizes those marked **Target**. For sectors with the same priority, it prefers lower attrition chance and then higher victory points. It waits when no sector qualifies.
- **Retry limits** — Set separate limits of 0–2 retries for manual and autonomous battles.

Both battle helpers let you select **1–8 units** by type, quantity, and minimum health. They exclude units assigned to city or arena defense and check the attacking formation before starting. Battles can change the attacking army and cost units.

### Controls and activity log

| Control | Action |
| --- | --- |
| Golden gate or <kbd>Alt</kbd> + <kbd>R</kbd> | Open or close the panel. Drag the gate or title bar to reposition it. |
| Header chevron / <kbd>Esc</kbd> | Collapse or expand the panel with the chevron. Press Escape to close it. |
| **Settings** | Select English, German, or automatic language detection. Assign or remove a shortcut that opens Guild Battlegrounds from your city. |
| **Log** | Filter success and failure notifications by helper. Browse individual entries or pages of 40, jump to either end, or clear the current world's history after confirmation. |
| **Info** | Check the game version, server, world, and helper version when reporting a problem. |

The browser saves your preferences and log separately for each world. If persistent log storage is unavailable, new events stay in the current tab.

## Gallery

Select any screenshot to see it at full size. The examples below use the English interface in Chromium with local demo data.

<p align="center">
  <a href="docs/gallery/overview.png"><img src="docs/gallery/overview.png" width="730" alt="Overview with 18 ready productions, six hidden rewards, nine occupied seats and six expedition attempts"></a>
</p>

In this city, **20** buildings have finished production, but only **18** can be collected. The rewards panel shows **six** available incidents, **five** of which are visible on the map.

| Production collection | Hidden rewards |
| --- | --- |
| <a href="docs/gallery/production.png"><img width="402" src="docs/gallery/production.png" alt="Five-minute collection timer with 18 collectible and two blocked buildings"></a> | <a href="docs/gallery/rewards.png"><img width="402" src="docs/gallery/rewards.png" alt="Manual collection with eight total rewards, six available and five visible"></a> |
| **Friends Tavern** | **Settings** |
| <a href="docs/gallery/tavern.png"><img width="402" src="docs/gallery/tavern.png" alt="Silver collection at 75 percent occupancy, requiring 12 of 16 seats"></a> | <a href="docs/gallery/settings.png"><img width="402" src="docs/gallery/settings.png" alt="English selected with Shift plus G assigned as a custom Battlegrounds shortcut"></a> |
| **Battlegrounds · Manual** | **Battlegrounds · Autonomous** |
| <a href="docs/gallery/battlegrounds.png"><img width="402" src="docs/gallery/battlegrounds.png" alt="Available sectors with Target and Stop markers, attack and defense actions"></a> | <a href="docs/gallery/autonomous.png"><img width="402" src="docs/gallery/autonomous.png" alt="Autonomous mode showing three matching sectors and adjustable attrition limits"></a> |
| **Guild Expedition** | **Activity log** |
| <a href="docs/gallery/expedition.png"><img width="402" src="docs/gallery/expedition.png" alt="Expedition army selection with two Legionnaires, six Rogues and minimum health controls"></a> | <a href="docs/gallery/log.png"><img width="402" src="docs/gallery/log.png" alt="World activity log with helper filters, battle outcomes and entry navigation"></a> |

## Setup

This guide covers the **WebSocket build**. It uses a local .NET server, a Tampermonkey loader, and a separate helper script. Start with the matching files below, the [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), and a browser with [Tampermonkey](https://www.tampermonkey.net/).

<details>
<summary>Using the original desktop package?</summary>

The [desktop ZIP](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/raw/main/FoE-Helper.Bot.zip) and its [changelog](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/blob/main/CHANGELOG.md) belong to the desktop distribution. If your extracted folder contains `BotNix.ClientApp.dll`, open a terminal in that folder and run the following command.

```sh
dotnet BotNix.ClientApp.dll
```

Older desktop documentation mentions Guild vs. Guild (GvG) attacks. The browser build shown here has dedicated panels for Guild Battlegrounds and Guild Expedition, with no separate GvG panel.

</details>

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The gate never appears | Check the server terminal, world pattern, and Tampermonkey permissions. Look for the first `[WS-Loader]` message in the console. |
| City counts show dashes | Return to your main city, exit reconstruction mode, and bring the tab to the foreground. Detection retries automatically. |
| A session disappears | Check for a newer connection using the last slot. The helper also stops when the socket closes or five seconds pass without a valid reply. |

For a reproducible [issue report](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/issues), include the affected helper, world, versions from **Info**, steps to reproduce, and the first relevant console message. Remove account details and keys.

## License

This independent project is unaffiliated with InnoGames. The [repository license](https://github.com/cfHxqA/Forge-of-Empires-Helper.Bot/blob/main/LICENSE.md) is [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International](https://creativecommons.org/licenses/by-nc-nd/4.0/).

[Back to top](#top)
