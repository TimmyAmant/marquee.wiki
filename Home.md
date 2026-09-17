# Marquee

A self-hosted dashboard that ties your media metadata together with what you
actually own. Browse TMDb, see at a glance whether something is already in
Plex or Jellyfin (or downloading), and send anything missing to Sonarr or
Radarr — from one page.

It runs on your own network next to the services it talks to. There's no
hosted version and no account with anyone else.

- **[Installation](Installation)** — Docker Compose or the Unraid template
- **[Configuration](Configuration)** — environment variables and connecting Plex, Jellyfin, Sonarr, Radarr, TMDb, TheTVDB, Trakt and notifications
- **[Household accounts and requests](Household-accounts-and-requests)** — admins, members, and the approval queue
- **[Access from outside your network](Access-from-outside-your-network)** — Cloudflare Tunnel, port forwarding, Authelia
- **[Marquee for Mac](Marquee-for-Mac)** — the native macOS client
- **[API](API)** — the JSON API native clients and scripts use
- **[Troubleshooting](Troubleshooting)** — including resetting a forgotten admin password

The [README](https://github.com/TimmyAmant/marquee) has the full feature list,
and every release is written up under
[Releases](https://github.com/TimmyAmant/marquee/releases).

> **Beta.** It's used daily against a real Plex/Sonarr/Radarr setup, but
> expect rough edges and schema changes between updates. Back up your database
> before updating.
