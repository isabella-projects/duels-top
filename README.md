# duels-top

Duel top of the LCS Counter-Strike 1.6 server, opened in the game's MOTD window: `http://duels.damyan.me`.

- **Keep "Enforce HTTPS" off** (Settings > Pages): the Steam client has Chrome 18 (2012) and can't open modern https.
- One finished HTML file per tab, made by a script in another repo: don't edit them by hand. They must work without JavaScript
  (off in the non-Steam client) and in Chrome 18 and old Internet Explorer (CSS 2.1, ES3).
- `data.js` = the tops (now invented players). Row: name, code, rating, change in 7 days, won, lost, best streak, favourite mode; best first.
- `/?p=<code>` marks that player, or adds the "You" row below the top 10 (needs JavaScript). This repo is public: codes are never SteamIDs.
