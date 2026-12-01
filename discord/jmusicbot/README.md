# JMusicBot

___

## Authors / Contributors

<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
    <tr>
        <td align="center">
            <a href="https://github.com/jagrosh">
                <img src="https://avatars.githubusercontent.com/u/12754382" width="50px;" alt=""/><br /><sub><b>John Grosh</b></sub>
            </a>
            <br />
            <a href="https://github.com/jagrosh/MusicBot/commits?author=jagrosh" title="Codes">💻</a>
            <a href="https://github.com/jagrosh/MusicBot/commits?author=jagrosh" title="Original Bot Creator">🤖</a>
        </td>
        <td align="center">
            <a href="https://github.com/parkervcp">
                <img src="https://avatars.githubusercontent.com/u/1207679" width="50px;" alt=""/><br /><sub><b>parkervcp</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=parkervcp" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=parkervcp" title="Original Egg Creator">🥚</a>
        </td>
        <td align="center">
            <a href="https://github.com/Software-Noob">
                <img src="https://avatars.githubusercontent.com/u/10975908" width="50px;" alt=""/><br /><sub><b>Software-Noob</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=Software-Noob" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=Software-Noob" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/Proxymiity">
                <img src="https://avatars.githubusercontent.com/u/25194496" width="50px;" alt=""/><br /><sub><b>Proxymiity</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=Proxymiity" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=Proxymiity" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/redthirten">
                <img src="https://avatars.githubusercontent.com/u/4533989" width="50px;" alt=""/><br /><sub><b>Red-Thirten</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=redthirten" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=iamkubi" title="Contributor">💡</a>
        </td>
        <td align="center">
            <a href="https://github.com/arif-banai">
                <img src="https://avatars.githubusercontent.com/u/6625454" width="50px;" alt=""/><br /><sub><b>Arif Banai</b></sub>
            </a>
            <br />
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=arif-banai" title="Codes">💻</a>
            <a href="https://github.com/pelican-eggs/chatbots/commits?author=arif-banai" title="Contributor">💡</a>
        </td>
    </tr>
</table>
<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

___

## Bot Description & Features

This egg installs the maintained version of JMusicBot from [arif-banai/MusicBot](https://github.com/arif-banai/MusicBot), which continues the original by [jagrosh](https://github.com/jagrosh/MusicBot). It needs Java 25, which the egg's image provides. Docs: [arif-banai.github.io/MusicBot](https://arif-banai.github.io/MusicBot/).

From the original project:
> A Discord music bot that's easy to set up and run yourself!

- Easy to run
- Fast loading of songs
- No external keys needed (besides a Discord Bot token)
- Smooth playback
- Server-specific setup for the "DJ" role that can moderate the music
- Clean and beautiful menus
- Supports many sites, including YouTube, Soundcloud, and more
- Supports many online radio/streams
- Supports local files
- Playlist support (both web/youtube, and local)

___

## Configuration

- If you can, edit the Startup Variables before starting the bot, because otherwise it will fail to start.
- `config.txt` lists every setting on its own line (`section.key = value`). Keep all the lines: if one is missing, the bot rewrites the file and the Startup Variables stop applying. Re-installing restores the egg's template (your old file is kept as `config.txt-old`).
- Most settings found in `config.txt` can be edited via the Startup Variables. Advanced settings not listed can still be edited manually via the File Manager. Available Startup Variables will take precedent over manual edits.

___

## Server Ports

There are no ports required for JMusicBot.
___

## Updating

Re-Installing the server via the panel will do the following:

1. Update the bot to the latest version.
2. Update the `config.txt` file to the latest version, and place the old one at `config.txt-old`.
3. Any local songs will remain and not be touched.
