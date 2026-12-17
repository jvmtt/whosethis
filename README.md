# De quem é essa? (Whose is this?)

A party game where a song plays and everyone tries to guess whose it is. The songs come from each player's Spotify top tracks. The interface is in Brazilian Portuguese.

**Play:** https://jvmtt.github.io/whosethis/

## How to play

1. The host opens the link on a computer and clicks **Criar sala com Spotify** (create room with Spotify).
2. Friends open the room link shown on the screen.
3. Each one picks **Entrar com Spotify** (join with Spotify: their songs enter the game and play on their device) or **Só dar palpites** (guess only, no sound).
4. The host chooses the number of rounds and clicks **Começar** (start).
5. Once everyone has voted, the song's owner and the scoreboard appear on every screen.

A correct guess is worth 1 point. The owner of the song scores nothing that round.

## Requirements

- Spotify Premium for anyone who wants to hear the music.
- Up to 5 Spotify accounts per app (development mode limit). Each one must be added under **User Management** in the Spotify dashboard.

## Run your own

1. Create an app at https://developer.spotify.com/dashboard with **Web API** and **Web Playback SDK**.
2. Publish `index.html` with GitHub Pages (**Settings → Pages**, `main` branch, root folder).
3. Under **Redirect URIs**, add your site's URL, including the trailing slash.
4. In `index.html`, replace `CLIENT_ID` with your app's ID and change the channel name in `canal` to your own.

## How it works

A single HTML file, with no server of its own:

- Spotify login with PKCE, no Client Secret.
- Web Playback SDK to play the song on each device.
- MQTT through EMQX's public broker so the devices can talk to each other.

Because the broker is public, nicknames and songs go through a third-party server. For a real launch, use your own.

## Troubleshooting

| Problem | Fix |
|---|---|
| `redirect_uri` rejected | The URL in the Spotify dashboard must match the site's URL exactly |
| "Spotify recusou" (Spotify refused) | Add the account under **User Management** |
| "A sala não respondeu" (the room did not respond) | Check the code and don't reload the host's tab |
| No sound on a phone | Tap **Ativar som e entrar**, or **Tocar o som** if it shows up |
