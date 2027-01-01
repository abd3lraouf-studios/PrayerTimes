<p align="center">
    <a href="README.md"><img src="art/readme/lang-en-on.svg" alt="English" height="30"></a>
    <a href="README.ar.md"><img src="art/readme/lang-ar.svg" alt="العربية" height="30"></a>
    <a href="README.fa.md"><img src="art/readme/lang-fa.svg" alt="فارسی" height="30"></a>
    <a href="README.id.md"><img src="art/readme/lang-id.svg" alt="Bahasa Indonesia" height="30"></a>
    <a href="README.ur.md"><img src="art/readme/lang-ur.svg" alt="اردو" height="30"></a>
</p>

<h1 align="center"><img src="art/readme/en/hero.svg" alt="PrayerTimes Pro. The last minutes before Maghrib, on your Mac." width="100%"></h1>

<p align="center">
    <a href="https://abd3lraouf.dev/download/prayertimes/macos"><img src="art/readme/en/download.svg" alt="Download for Mac. Free, with no ads and no account" width="560"></a>
</p>

<p align="center">
    <a href="https://abd3lraouf.dev/projects/prayertimes/"><img src="art/readme/en/site.svg" alt="See it on abd3lraouf.dev" height="44"></a> &nbsp; <a href="https://apps.apple.com/app/id6763390896?mt=12"><img src="https://developer.apple.com/app-store/marketing/guidelines/images/badge-download-on-the-mac-app-store.svg" alt="Download on the Mac App Store" height="44"></a>
</p>

https://github.com/user-attachments/assets/ca42d489-a091-4105-bb70-f2867d682b52

<p align="center"><img src="art/readme/en/card-a.svg" alt="You know those minutes. The table is set, somebody keeps checking the clock, and the whole house is listening for one sound." width="100%"></p>

<p align="center"><img src="art/readme/en/card-b.svg" alt="Most days go by differently. You were only going to finish one more thing, and you look up to find Asr nearly gone." width="100%"></p>

<p align="center"><img src="art/readme/en/card-c.svg" alt="Keep your prayers close. One glance tells you how long you have. Then an adhan you love, and a reason to stop." width="100%"></p>

<p align="center">
    <a href="https://abd3lraouf.dev/prayertimes/film/en"><img src="art/readme/en/film.svg" alt="Play the film: a working day on the Mac, with the prayers in it" width="100%"></a>
</p>

<p align="center">
    <a href="https://abd3lraouf.dev/download/prayertimes/macos"><img src="art/readme/en/download.svg" alt="Download for Mac" width="440"></a>
</p>

<p align="center"><a href="https://abd3lraouf.dev/ramadan/">Ramadan 2027 timetables for 75 cities, each with a free PDF to print</a></p>

## Privacy

<details>
<summary>What the app sends, and what it never does</summary>


No advertising, no accounts, and nothing that tracks you across apps or the web. Prayer times are calculated entirely on your Mac, and your **precise** location is never transmitted. This is everything that does leave the Mac:

- **Usage counts** from both builds, with how the app last closed, and crash reports from the direct download. They say which features are used — that a prayer was marked, for example — under a random number made for this installation, and another made anew each time the app starts. With something that went wrong come the last things the app did before it, the kind of Mac and how it stood: memory, load, network. Never your location, the log itself, your licence key or anything you type. One switch turns them off: Settings → General → Privacy. After that the direct build sends only two checks that protect the licence: a key it could not read, and signs of tampering.
- **Your place, to name it.** The app rounds your position to ~1.1 km and asks Apple's geocoder for the city; the map in the location picker is Apple's too. Sending that coarsened coordinate to **OpenStreetMap Nominatim** instead — which Indonesian, Persian and Urdu need for a correctly-written name — is **off by default** and opt-in under Settings → Prayer Times → Location. Searching for a city sends OpenStreetMap the text you type.
- **Your area, for the weather in the living scenes** (Premium). While a scene is on screen, your position is rounded to ~11 km and sent to our server with no identifier. Our server asks **MET Norway** for the forecast, and MET Norway never sees your Mac. We keep that area's forecast for an hour or more, and nothing about who asked. You can switch it off in Settings → Appearance → Scenes.
- **Proof of Premium.** Premium sounds and scenes download on demand from our own server, which first checks your licence, or your App Store transaction number with Apple. The free ones need no proof.
- **Your licence** (direct build). Activating it, and checking it again later, sends our server and Polar the key, what kind of Mac it is, and a four-character tag that tells two alike apart. Never the Mac's name or serial number.
- **The free week.** Nothing is sent until you press Start. The direct build then sends our server a code that stands for this Mac, kept for up to two years so the week is given once. On the App Store, Apple keeps the record instead.
- **Your prayer log and preferences, if you switch on iCloud sync.** They travel through **your own** iCloud to your other Macs, never through a server of ours. It is off until you turn it on. If you donated, your own iCloud also remembers your badge.
- **What you think of the app** (direct build), only if you write it and press Send.
- **Messages from us.** Every three hours or so the app fetches one small list from our server, the same for everyone; which messages are for you is decided on your Mac. If one asks a question and you press Send, we keep your answer, your note, the app's version and its language, and nothing that says who you are. Settings → General → Privacy turns messages off, except word of something broken.

The direct build checks for its own updates and for today's price; App Store builds get both from Apple. Whoever answers a request sees your internet address, as anywhere on the web. Our server uses it only to limit repeated requests, and does not keep it.

Pausing media during the adhan is optional. When you allow it under Privacy & Security → Automation, the app asks Music, TV or Spotify — only one that is already running — whether it is playing, to pause and to play again, and nothing else. Travel mode keeps your home and where you are on this Mac; neither is synced or sent. Finding a break for each prayer between meetings reads your calendar on this Mac, and only once you allow it; your events never leave the Mac.

**Contact.** PrayerTimes Pro is made by abd3lraouf, LLC. For questions about privacy or your data, email [support@abd3lraouf.dev](mailto:support@abd3lraouf.dev) or call [+1 (917) 920-5169](tel:+19179205169).

## License

PrayerTimes Pro is **closed source**. This repository hosts issues, discussions, and press assets only. The application is distributed under its own End User License Agreement — see the [Mac App Store listing](https://apps.apple.com/eg/app/prayer-times-pro-menubar/id6763390896?mt=12) or the [product page](https://abd3lraouf.dev/projects/prayertimes/).

</details>
