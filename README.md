# WildLevelShift

Pushes wild dino levels toward the top of their level group, like on Ragnarok
and The Center. Works on every map, with a separate setting per map.

## Download

Get the latest zip under **[Releases](../../releases/latest)**.

## Installation

1. Requires [AsaApi](https://ark-server-api.com) 2.1 or newer.
2. Unzip and place the `WildLevelShift` folder in
   `ShooterGame\Binaries\Win64\ArkApi\Plugins\`
3. Restart the server.

> **Antivirus warning:** all my plugins are protected with Themida to prevent copying.
> Some antivirus programs flag Themida-protected files as suspicious; this is a false
> positive. If your antivirus blocks the DLL, add an exception for the plugin folder.

## Configuration

`config.json`:

| Setting | Meaning |
|---|---|
| `Enabled` | `true` to turn the plugin on. |
| `LevelShift` → `Default` | How far wild dino levels are pushed up, from 0 to 1. 0 = no push (vanilla Island), 0.5 = like Ragnarok, 1 = every dino at the top of its group. The maximum level does not change. |
| `LevelShift` → `<MapName>` | Optional value for one map, e.g. `"ScorchedEarth_WP": 0.75`. The server log shows the map name at start. |

`config-commented.json` contains the same settings with explanations.

## Support

Report bugs under **Issues** or on Discord: <https://discord.gg/Z5ES5SjbD5>

## License

Free to use on your own servers. Not for resale or re-upload. See [LICENSE](LICENSE).
