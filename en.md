# Aegis: your data

[Français](fr.md)

Aegis is a free Discord bot for running a server. It is not affiliated with Discord.

*Last updated: December 31, 2026.*

## What the bot keeps

- **Each server's settings**: language, chosen channels and roles.
- **The server's rules**: their text and, if there is one, their image.
- **Role panels**: their text, their image if there is one, and the roles offered.
- **Voice channels opened by the bot**: their owner's ID, deleted with the channel.
- **The server's members, only if the goodbye message is on**: their ID and the date they joined, to announce a departure missed during an outage. Deleted when the person leaves, or when the goodbye message is turned off.
- **Tickets**: the ID of the person who opened it and the chosen subject, deleted with the channel. What is written there stays on Discord, the bot keeps none of it.
- **The welcome and goodbye messages**: their text and, if there is one, their image.

When you accept a server's rules, the bot gives you a role. A role button gives you that role or takes it back. The bot keeps no list of the people who accepted or took a role.

The bot does not read channel messages.

## Who can see it

- The bot's replies to you are visible only to you.
- If a server has chosen a channel for the bot's log, anyone who can see that channel can read who accepted the rules, who took or gave back a role, who created a voice channel or banned someone from one, and who changed a setting.
- The bot owner can access the database for maintenance and troubleshooting. They also see which servers use the bot, and the name of whoever publishes or removes the rules or a role panel, or changes the language.

Nothing is sold and nothing is used for advertising.

## How long

| Data | Kept for |
| --- | --- |
| Rules and role panels | Until "Remove" in `/config` |
| A server's settings, rules included | 30 days after the bot leaves |
| Backups | The last 30 |
| Log messages | Until server staff delete them |

## Deleting your data

An administrator deletes the rules and role panels with "Remove", in `/config`. For anything else, or a question, use the [Issues](https://github.com/TraffyOFF/Aegis-privacy/issues) tab of this page. It is public: do not post anything personal there.

## Other services

- **Discord**: the bot runs on it, under [its own policy](https://discord.com/privacy). No data is sent anywhere else.
