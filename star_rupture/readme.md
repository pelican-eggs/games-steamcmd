# Star Rupture

> [!IMPORTANT]
> Keep in mind that the game is still in EARLY ACCESS

StarRupture is a first-person open world base-building game with advanced combat and tons of exploration. Play alone or in a group on this sublime and ever-changing planet, extract and manage resources, create your complex industrial system and fight off hordes of alien monsters. Developed by Creepy Jar.

## Required Ports

| Port  | Protocol     | Default     | Notes     |
|-------|--------------|-------------|-----------|
| 7777  | **UDP only** | Game        | mandatory |
| 27015 | UDP          | ServerQuery | optional  |

> [!IMPORTANT]
> **Security & Hotfix 0.4.1 (Update 3: Custom Game):**
> - **UDP only:** Do **not** forward the game port over TCP. Forward **UDP only** to prevent external access to the Unreal Engine Remote Control HTTP interface.
> - **Remote Control Mitigation:** `DISABLE_REMOTE_CONTROL` is enabled (`1`) by default, passing `-RCWebControlDisable -RCWebInterfaceDisable`. Set it to `0` only if you need the in-game Server Manager behind a firewalled TCP port.
> - **Branch Note:** Since Hotfix 0.4.1, Dedicated Servers run on the **default public branch** (`SRCDS_APPID=3809400`). The temporary `v.0.3.5_for_ds` client beta branch has been disabled — leave `SRCDS_BETAID` empty and ensure clients are on the Default Public Version.

## Installing the server

When using the egg to create the server and if this is the first time you install the game, ensure that the "create new game" variable is set to **true** and the "load saved game" variable to **false**.

Launch the server creation and wait for the installation to finish.

When the installation is done stop the server.

Set the "load saved game" variable to **true** while setting the "create new game" variable to **false**

> [!IMPORTANT]
> If you want to password protect the game session follow the instructions below

1. Go to https://starrupture-utilities.com/passwords/
2. Enter a strong password into the Player Join Password field
3. Click "Encrypt"
4. Copy the json content (use the "Copy PlayerPassword.json" button)
5. Use the Files explorer of the pterodactyl/pelican server and create a file named "PlayerPassword.json" in the server root
6. Paste the json content into the file

> [!IMPORTANT]
> If you want to password protect the server management (disabled for now) follow the instructions below

1. Go to https://starrupture-utilities.com/passwords/
2. Enter a strong password into the Admin Password field
3. Click "Encrypt"
4. Copy the json content (use the "Copy Password.json" button)
5. Use the Files explorer of the pterodactyl/pelican server and create a file named "Password.json" in the server root
6. Paste the json content into the file

**Launch the game and enjoy!**

> [!IMPORTANT]
> Keep in mind that the game is still in EARLY ACCESS
> All the necessary debugging information is available in this discussion: [https://steamcommunity.com/app/1631270/discussions/0/684116375920420939](https://steamcommunity.com/app/1631270/discussions/0/684116375920420939)
> You can also read the dedicated page in this unofficial wiki: https://wiki.starrupture-utilities.com/en/dedicated-server
