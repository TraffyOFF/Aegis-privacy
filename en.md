# Aegis: your data

[Français](fr.md) · [Terms of use](terms-en.md)

Aegis is a free Discord bot for running a server. It is not affiliated with Discord.

*Last updated: January 2, 2027.*

## What the bot keeps

- **Each server's settings**: language, chosen channels and roles.
- **The server's rules**: their text and, if there is one, their image.
- **Free messages**: their text, their image if there is one, and the roles to notify.
- **Role panels**: their text, their image if there is one, and the roles offered.
- **Voice channels opened by the bot**: their owner's ID, deleted with the channel.
- **The server's members, only if the goodbye message is on**: their ID and the date they joined, to announce a departure missed during an outage. Deleted when the person leaves, or when the goodbye message is turned off.
- **Tickets**: the ID of the person who opened it and the chosen subject, deleted with the channel. What is written there stays on Discord, the bot keeps none of it.
- **Who is in voice, only if the server logs voice**: the person's ID, the channel and the time they joined, deleted when they leave.
- **Sanctions given with `/mod`**: the person's ID and the staff member's, the sanction, the reason and the date. Kept for one year. A temporary ban also keeps its end date, deleted when it ends.
- **Monitored bots, if the server chose some**: their ID and when they went down, deleted when they are back.
- **Announcements written with `/mod`**: the text of the last 25, so they can be edited. Deleted with the announcement. The server's log keeps the previous text when one is edited.
- **Running polls**: the question, the choices, and who voted for what. Deleted when the poll ends or is cancelled: its message only keeps the number of votes.
- **Suggestions**: the text, the ID of the person who wrote it, and who voted for or against. Votes are deleted as soon as the team answers, the rest when the suggestion is declined, done or deleted. The message keeps the author, the answer and the totals.
- **Reports waiting for an answer, if the server turned them on**: the ID of the person who reports and of the message's author, the reason, and the start of the reported message. Deleted as soon as the team answers. The message posted in the team's channel keeps all of this and the answer.
- **Channels closed with `/mod`**: their previous permissions and the reason, deleted when they reopen.
- **Roles given automatically, if the server uses them**: the person's ID and the role, so it is not given again if they remove it. Deleted when they leave the server.
- **Microphones muted by the bot in a voice channel**: the people's IDs, deleted once their microphone is given back.
- **The welcome and goodbye messages**: their text and, if there is one, their image.

When you accept a server's rules, the bot gives you a role. A role button gives you that role or takes it back. The bot keeps no list of the people who accepted or took a role with a button.

If a server has a log, the bot reads the messages in its channels to log those that are edited or deleted. The latest messages stay in its working memory, never in its database, and are gone when it stops. It also holds the latest lines of the log there: if anyone other than the server owner deletes one, the bot puts it back. Messages in tickets are never copied to the log. When a staff member deletes messages with `/mod`, the bot reads the latest ones in the channel, and the log may repeat how they begin.

Discord also sends the bot members' status (online or not) and activity. It only looks at the bots the server asked it to monitor: the rest is ignored and never stored.

## Who can see it

- The bot's replies to you are visible only to you.
- Nobody can see on Discord who voted for what, in a poll or on a suggestion: only the totals are shown.
- A suggestion is posted with the name of the person who wrote it. A discussion thread can open under it: the bot keeps nothing from it.
- A report is read in a channel kept for the server's team, with the name of the person who reports. The author of the reported message is not told.
- A person's sanctions can be read with `/mod`, by server administrators and the roles they chose. The reason is also written in the server's audit log, on Discord's side.
- If a server has chosen a channel for the bot's log, anyone who can see that channel can read who accepted the rules, who took or gave back a role, who was given or lost one by staff, who created a voice channel or banned someone from one, and who changed a setting. Depending on what the server chose, they can also read arrivals and departures with the account's age, edited or deleted messages, nickname and role changes, sanctions and their reason, channel and permission changes, and time spent in voice.
- If a server has set up its backup, a copy is posted at most once a day in one of its private channels. It can hold banned accounts with the reason, channels, roles and permissions, the ID, name and roles of members, the bot's settings and the sanctions. The bot refuses a channel that anyone other than administrators can see. Neither the ban list nor the member list is stored in the bot's database.
- The bot owner can access the database for maintenance and troubleshooting. They also see which servers use the bot, and the name of whoever publishes or removes the rules or a role panel, or changes the language.

Nothing is sold and nothing is used for advertising.

## How long

| Data | Kept for |
| --- | --- |
| Rules, free messages and role panels | Until "Remove" in `/config` |
| A server's settings, rules included | 30 days after the bot leaves |
| Sanctions | One year, or 30 days after the bot leaves; a warning can be removed earlier |
| Announcements | The last 25, until "Remove" |
| Poll votes | Until the poll ends |
| Suggestions and their votes | Votes: until the answer. Suggestion: until it is declined, done or deleted |
| Reports | Until the team answers |
| Roles given automatically | Until the person leaves |
| The bot's own backups | The last 30 |
| A server's backups, in its channel | The last 30, one year at most; the latest one stays. After "Remove", server staff delete those already posted |
| Log messages | Until server staff delete them |

## Deleting your data

An administrator deletes the rules, free messages and role panels with "Remove", in `/config`. For anything else, or a question, use the [Issues](https://github.com/TraffyOFF/Aegis-privacy/issues) tab of this page. It is public: do not post anything personal there.

## Other services

- **Discord**: the bot runs on it, under [its own policy](https://discord.com/privacy). No data is sent anywhere else.
