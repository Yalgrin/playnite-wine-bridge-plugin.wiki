## Library integrations

| Linux launcher |                     Integrated libraries                      | Detecting installed games |                                                                 Installation & uninstallation                                                                  | Launching | Notes                                     | 
|:--------------:|:-------------------------------------------------------------:|:-------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------:|:---------:|-------------------------------------------|
|     Steam      |                             Steam                             |             ✅             |                                                                               ✅                                                                                |     ✅     |                                           |
|     Heroic     |                    GOG<br/>Amazon<br/>Epic                    |             ✅             | ⚠️ <br/>Cannot install/uninstall from Playnite; it will launch Heroic client for you to do that manually. After it completes Playnite will properly detect it. |     ✅     |                                           |
|     Lutris     | GOG<br/>Amazon<br/>Epic<br/>EA App<br/>Battle.net<br/>Itch.io |             ✅             |     ️⚠️ <br/>Cannot uninstall games from Playnite; it will launch Lutris for you to do that manually. After it completes Playnite will properly detect it.     |     ✅     |                                           |
|    Itch.io     |                            Itch.io                            |             ✅             |                                                                               ️✅                                                                               |     ✅     | Requires **Advanced process integration** |

## Library configuration

In the best case scenario, you should be able to use the plugin without much configuration. All the paths for the
necessary launchers should be detected automatically.

<details>
<summary><b>Example configuration</b></summary>

![Example configuration](assets/libraryBasicConfig.png "Example configuration")
</details>

<details>
<summary><b>Details</b></summary>

- **Tracking directory (Linux)** - directory used to track running processes from Wine. By default, it's set to `/tmp`
  folder. You can leave it as is.
- **Steam data path (Linux)** and **Steam executable path (Linux)** – paths to Steam data folder and executable. The
  data folder is the one containing `steamapps` and `userdata` directories. Typical configurations:
    - For native installation - `/home/<user>/.local/share/Steam` and `steam`
    - For flatpak installation - `/home/<user>/.var/app/com.valvesoftware.Steam/.local/share/Steam` and
      `flatpak run com.valvesoftware.Steam`
- **Heroic data path (Linux)** and **Heroic executable path (Linux)** – paths to Heroic data folder and executable. The
  data folder is the one containing folders such as `gog_store`, `nile_store` and `legendaryConfig`. Typical
  configurations:
    - For native installation - `/home/<user>/.config/heroic` and `heroic`
    - For AppImage installation - `/home/<user>/.config/heroic` and `<path_to_Heroic_AppImage_file>`
    - For flatpak installation - `/home/<user>/.var/app/com.heroicgameslauncher.hgl/config/heroic` and
      `flatpak run com.heroicgameslauncher.hgl`
- **Lutris data path (Linux)** and **Lutris executable path (Linux)** – paths to Lutris data folder and executable. The
  data folder is the one containing database file `pga.db` and folders such as `games` and `runners`. Typical
  configurations:
    - For native installation - `/home/<user>/.local/share/lutris` and `lutris`
    - For flatpak installation - `/home/<user>/.var/app/net.lutris.Lutris/data/lutris` and
      `flatpak run net.lutris.Lutris`
- **Itch.io data path (Linux)** and **Itch.io executable path (Linux)** – paths to Itch.io data folder and executable.
  The
  data folder is the one containing folders such `apps` and `broth`. Typical
  configurations:
  - For native installation - `/home/<user>/.config/itch` and `/home/<user>/.itch/itch`
  - For flatpak installation - `/home/<user>/.var/app/io.itch.itch/config/itch` and
    `flatpak run io.itch.itch`

</details>

After that, go to the Integrations tab and select the ones you want to use.

<details>
<summary><b>Example configuration</b></summary>

![Example configuration](assets/libraryIntegrations.png "Example configuration")
</details>

## Usage

Supported libraries should work more or less the same as on Windows. All install, uninstall and launch actions will be
redirected to the target launcher. If you select multiple integrations for the same library, you will be prompted
which launcher you want to use for that action.

## Known issues

See [Issues](Issues) for details.