# Mendil

### Authors / Contributors
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/ulaski">
                <img src="https://avatars.githubusercontent.com/u/30628206" width="50px;" alt=""/><br /><sub><b>ulaski</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=ulaski" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=ulaski" title="Maintains">🔨</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

### Description

From Mendil's [GitHub](https://github.com/ulaski/mendil):

> Song requests for your TeamSpeak server. Write a song in chat and Mendil plays it in your channel.

People type `!play` with a YouTube or Spotify link or a song name in the channel chat, and Mendil plays it in the voice channel. It has a queue, internet radio for when the queue is empty, admin and listener roles from TeamSpeak server groups, and a web panel. It works with TeamSpeak 3 and TeamSpeak 6 servers.

The egg uses Mendil's native engine, which speaks the TeamSpeak protocol itself, so no TeamSpeak client is needed. The install script downloads a Mendil release and a standalone [yt-dlp](https://github.com/yt-dlp/yt-dlp) into the server folder; Mendil keeps yt-dlp up to date by itself.

___

### Setup

- Set **TeamSpeak server** to your TeamSpeak server's address. It must be reachable from the node, so a TeamSpeak server on the same node is usually its public or LAN IP, not `localhost`.
- Set the **server password** if your TeamSpeak server has one.
- The web panel password is printed in the console on first start, unless you set one.
- Reinstalling the server updates Mendil and keeps `.ts3client` (the bot's identity and saved queue) and `cache`.

More in Mendil's [Pterodactyl guide](https://ulaski.github.io/mendil/guides/pterodactyl/).

___

### Server Ports

| Port    | default |
|---------|---------|
| Web panel | any |

The server's port is the web panel's port. Mendil connects out to TeamSpeak and needs no other port.

### Minimum RAM

512 MB (about 160 MB in use while fetching and playing songs). 1 GB of disk, most of it for songs downloaded ahead.
