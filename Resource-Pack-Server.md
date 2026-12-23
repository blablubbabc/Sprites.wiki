During startup, the Sprites plugin generates a resource pack that contains a custom font for every loaded spritesheet (see [Spritesheet Fonts](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts)). Players need this resource pack to see the sprites.

You can distribute the resource pack in the following ways:
- Let the **integrated resource pack server** send it to your players whenever they join the server (recommended, see below).
- Manually distribute the generated file `plugins/Sprites/resourcepack/Sprites.zip`, e.g. by uploading it to some web hoster and linking it in the `resource-pack` setting of your `server.properties`.

However, there are some limitations with the manual approach:
- You will have to re-upload the generated resource pack whenever it changes.
- Some plugin features, e.g. the [Glyph Debug View](https://github.com/blablubbabc/Sprites/wiki/Debugging#glyph-debug-view), require the resource pack server to dynamically add and remove additional resource packs from players.
- Other plugins, such as for example [RetroGames](https://github.com/RetroGamesPlugin/RetroGames), may also rely on Sprites' integrated resource pack server to dynamically serve their own resource packs to players.

Note: It is usually not required to merge resource packs into a single server resource pack: The server can dynamically send several resource packs to players, and only when they are actually needed.

## How It Works

The resource pack server is a small HTTP server that runs inside your Minecraft server:
1. Whenever the resource pack changed, Sprites sends it to all online players. Players who join later receive it when they join.
2. The player's client downloads the resource pack from the resource pack server and applies it. The download URL contains the hash of the resource pack, so clients never reuse an outdated cached version.
3. If the resource pack did not change, e.g. after a plugin reload, it is not sent again. Players keep the resource pack until they leave the server.

## Setup

1. Make sure that `resource-pack.server.enabled` is `true` in the config.
2. Choose a port that players can reach (default: `7270`) and open it in your firewall or server host panel. If your host does not provide an additional port, see [Serving on the Minecraft Port](#serving-on-the-minecraft-port).
3. Set the `public-url` to the URL that players use to reach this port, e.g. `http://play.example.com:7270`.
4. Restart the server, or reload the plugin with `/sprites reload`.

During startup, the plugin logs the address that it serves on and the public URL, e.g.:
```
Resource pack server started on 0.0.0.0:7270. Public URL: http://play.example.com:7270
```

## Configuration

All settings are located in the `resource-pack.server` section of the config:

| Setting | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Whether to run the resource pack server. If disabled, players are not prompted to download the resource pack. |
| `use-minecraft-port` | `false` | Whether to serve the resource packs on the port of the Minecraft server instead of a separate port. See [Serving on the Minecraft Port](#serving-on-the-minecraft-port). |
| `bind-address` | `"0.0.0.0"` | The network address that the resource pack server binds to. `0.0.0.0` binds to all addresses. |
| `port` | `7270` | The port that the resource pack server binds to. Players must be able to reach it. |
| `threads` | `2` | The number of threads that handle resource pack downloads at the same time. |
| `public-url` | `"http://127.0.0.1:{port}"` | The publicly reachable base URL of the resource pack server that is sent to players.<br>The default only works for players on the same machine as the server, e.g. for local testing.<br>If empty, the URL is derived from the `server-ip` in the `server.properties`, or otherwise from the `bind-address`.<br>`{port}` is replaced by the port of the resource pack server.<br>This needs to use the actual host and port: SRV records of your server address do not work. |
| `required` | `false` | Whether players are required to accept the resource pack. See [Required Resource Pack](#required-resource-pack). |

## Serving on the Minecraft Port

If your server host does not provide an additional port, or you don't want to use an additional port for other reasons, enable `use-minecraft-port`: The resource pack server then serves the resource packs on the port of your Minecraft server, by detecting the HTTP requests of the download among the incoming connections.

- The `bind-address`, `port` and `threads` settings are ignored.
- The `public-url` needs to use the port of the Minecraft server, e.g. `http://play.example.com:25565`.
- This does not work behind proxies like BungeeCord or Velocity, since the proxy does not forward the HTTP requests to your server.

## Required Resource Pack

If `required` is enabled, players cannot play without the resource pack:
- Players who decline the resource pack are disconnected.
- Players whose download or loading of the resource pack fails are kicked.

Players with the permission `sprites.resourcepack.bypass` (default: `op`) are allowed to decline the resource pack.

Note: This "required" check is mostly about catching failed downloads of normal clients and have them try the download again during the next login. Resource packs cannot really be enforced, since modded clients can simply report that the resource pack was loaded, while not actually applying it.

## Files

- `plugins/Sprites/resourcepack/Sprites.zip`: The generated resource pack. It is rewritten whenever the content changes.
- `plugins/Sprites/server/packs/<namespace>/<key>/<hash>.zip`: The resource packs served by the resource pack server. One file per version, e.g. `sprites/resource_pack/<hash>.zip` for the resource pack of the Sprites plugin. The resource pack server only serves files from this folder.

If possible, the files inside `server/packs` are hard links to the original resource pack files, so they do not take up additional space. If the files are located on different drives, they are copies instead.

Example: Another plugin may generate a resource pack into its own plugin data folder and then register it with the Sprites resource pack server: We create a hard link to the original file, so that the file contents don't change in the middle of downloads, e.g. if the plugin later replaces the file with a different version of the resource pack.

Old versions are deleted automatically:
- When a plugin registers a new version of a resource pack, and all downloads of the previous versions complete.
- 10 minutes after the plugin startup, and every hour afterwards: The plugin deletes all files that are no longer used, i.e. no longer registered by any enabled plugins.

You can safely delete the `server/packs` folder while the server is stopped: The files are restored when the resource packs are registered again.

## Troubleshooting

- **Players are not prompted to download the resource pack:** Check the log during startup. Make sure that the resource pack server is enabled and that `public-url` is configured correctly or can be determined correctly during startup.  
  If you have the `sprites.resourcepack.bypass` permission and you previously declined the resource pack download, you can re-enable the resource pack prompt in the server settings of your Minecraft client's server list.
- **The download fails:** Open the public URL followed by the path of a stored file, e.g. `http://play.example.com:7270/sprites/resource_pack/<hash>.zip`, in a browser on a different machine. If it does not load, check your firewall, the port and the `public-url`.
- **It only works for you, but not for other players:** The default `public-url` (`127.0.0.1`) only works on the same machine as the server.
- **Players behind a proxy fail to download:** `use-minecraft-port` does not work behind proxies. Use a separate port instead.
