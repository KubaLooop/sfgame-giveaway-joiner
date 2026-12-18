# SFGame Giveaway Joiner

A Windows app that watches the **[twitch.tv/sfgameofficial](https://twitch.tv/sfgameofficial)** chat,
spots a giveaway from the `!word` spam, enters on its own, and when you get drawn it replies in chat
within seconds so the win doesn't expire. Czech & English.

Windows appka, která hlídá chat **[twitch.tv/sfgameofficial](https://twitch.tv/sfgameofficial)**,
pozná giveaway podle spamu `!slova`, sama se zapojí a když tě vylosují, do pár sekund odpoví v chatu,
aby výhra nepropadla. Čeština i angličtina.

![Screenshot](screenshot.png)

### ⬇️ [Download the latest version / Stáhnout nejnovější verzi](../../releases/latest)

Grab **`SfgGiveaway.exe`** from the latest release. / Stáhni **`SfgGiveaway.exe`** z nejnovějšího release.

---

## 🇬🇧 English

### Get started
1. **Download** `SfgGiveaway.exe` from [Releases](../../releases/latest) and run it.
   SmartScreen may warn about an "unknown publisher" → *More info → Run anyway*.
2. Click **Log in with Twitch** and confirm the code at twitch.tv/activate (once; the token refreshes itself).
3. The app shows your **activation ID**. Send it on Discord to get your **license key**.
4. Paste the key, click **Activate**, then **Start**. The app now watches the chat for you.

Switch language top-right (🌐 English / Čeština).

### License
- A **full license** is tied to your Twitch account — it won't work on anyone else's, so there's no point sharing it.
- A **free trial** runs for real until the app records **your first win**; after that you need a full license.

Get a license on Discord: **`.jbuff`**

### How it works
- Detects a giveaway when enough people spam the same `!word` (or a mod/streamer starts it).
- Enters with ~7 messages spread over a minute, always above slow mode; each one is slightly varied so
  Twitch won't drop it as a duplicate.
- Follows the chat if the giveaway word changes; stops when entries close and waits for the draw.
- On your win it fires 1–2 random replies after a short, human-like delay.
- Stops writing if you get a timeout or ban. Stats survive a restart.

> ⚠️ Auto-entering may be against a giveaway's rules and mods can time you out or ban you for it.
> Use at your own risk.

---

## 🇨🇿 Česky

### Jak začít
1. **Stáhni** `SfgGiveaway.exe` z [Releases](../../releases/latest) a spusť ho.
   SmartScreen může varovat „neznámý vydavatel" → *Další informace → Přesto spustit*.
2. Klikni na **Přihlásit přes Twitch** a potvrď kód na twitch.tv/activate (jednou, token se obnovuje sám).
3. Appka ti ukáže **ID pro aktivaci**. Pošli ho na Discordu a dostaneš **licenční klíč**.
4. Klíč vlož, dej **Aktivovat** a pak **Start**. Appka hlídá chat za tebe.

Jazyk přepneš vpravo nahoře (🌐 Čeština / English).

### Licence
- **Plná licence** je navázaná na tvůj Twitch účet – na jiném nefunguje, takže nemá smysl ji sdílet.
- **Free trial** funguje naostro, dokud appka nezaznamená **tvoji první výhru**; pak je potřeba plná licence.

Licenci koupíš na Discordu: **`.jbuff`**

### Jak to funguje
- Giveaway pozná, když stejné `!slovo` začne spamovat dost lidí (nebo ho spustí mod/streamer).
- Zapojí se ~7 zprávami rovnoměrně během minuty, vždy nad slow mode; každá je trochu jiná, aby ji
  Twitch nezahodil jako duplikát.
- Když se změní slovo giveawaye, přejde na nové; po uzavření přihlášek počká na losování.
- Při tvé výhře pošle 1–2 náhodné odpovědi s krátkým, lidským zpožděním.
- Při timeoutu/banu přestane psát. Statistiky přežijí restart.

> ⚠️ Automatické zapojování může být proti pravidlům giveawaye a moderátoři za to můžou dát timeout/ban.
> Používej na vlastní riziko.
