# s&box

### Authors / Contributors

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/redthirten">
                <img src="https://avatars.githubusercontent.com/u/4533989" width="50px;" alt=""/><br /><sub><b>Red-Thirten</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/games-steamcmd/commits?author=redthirten" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/games-steamcmd/commits?author=redthirten" title="Maintains">🔨</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### Game Description

From the Steam [Store Page](https://store.steampowered.com/app/590830/sbox/):
> A sandbox game from the people who made Garry's Mod

___

### Installation/System Requirements

|  | Bare Minimum | Recommended |
|---------|---------|---------|
| Processor | 64-bit processor | --- |
| RAM | 1024 MiB | >4096 MiB |
| Storage | 10240 MiB | More, depending on added mods/content |
| Host OS | Most stable 64-bit Linux OS branches should work. | Using the latest kernel version for your installed OS can prevent some edge-case installation/boot issues. |
| Game Ownership | Not required | --- |

___

### Server Ports

| Port | Default | Protocol | Required |
|---------|---------|---------|---------|
| **Primary** | 27015 | UDP | **Yes** |
| Query | 27016 | UDP | No |

___

### Joining the Server

a. Join normally via the in-game server browser under the "Internet" tab.

***OR***

b. Copy the Steam ID printed during server startup and run `connect <Steam ID>` via the in-game console.

> [!NOTE]
> You can only connect to your server through Steam’s proxy relay system. This means connections are routed through Steam’s servers, and your dedicated server’s IP address is not exposed. Therefore, `connect <local IP>` will not work!

___

### Console Commands

Console commands do not work at this time (may require Yolk/image update).

___

### User Permissions

Please reference the [official docs](https://sbox.game/dev/doc/networking/dedicated-servers/user-permissions).

___

### Mounts

Mounts are configured via `config/mounts.json`, in conjunction with Pelican's Mounts system. Please reference [s&box's](https://sbox.game/dev/doc/networking/dedicated-servers/server-mounts) and [Pelican's](https://pelican.dev/docs/guides/mounts/) official docs for setup instructions.
