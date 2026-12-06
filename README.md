# 🎬 jellyfin-kit - Your Own Private Movie Library

[![Download jellyfin-kit](https://img.shields.io/badge/Download-jellyfin--kit-blueviolet?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Acromegaliacanaliculus452/jellyfin-kit/releases)

jellyfin-kit turns your computer into a private streaming service that belongs to you. No subscriptions, no monthly fees, no company deciding which movies disappear from your library next month. You pick the films and shows, the kit handles the rest.

One command installs the player, the search tools, the shelves, and the downloader. Watch at home on your TV, or from anywhere in the world.

[Visit this link to download the application.](https://github.com/Acromegaliacanaliculus452/jellyfin-kit/releases)

---

## 🚀 Getting Started

You do not need to be a programmer to use jellyfin-kit. If you can install a normal Windows program and follow a few on-screen prompts, you can do this.

Here is the short version of what happens:

1. You download jellyfin-kit from the link above.
2. You run it on a Windows computer you own — the one that stays at home.
3. The kit sets up the player, the shelves, the search, and the downloader for you, all at once.
4. You open the player on your TV, laptop, tablet, or phone and start watching.

That is the whole idea. Your computer does the work, and your media stays on hardware you control.

A useful way to think about it: most streaming apps rent you access to movies stored in someone else's building. jellyfin-kit stores the movies in *your* building, and you hold the key.

---

## 📥 Download and Install

[![Download jellyfin-kit](https://img.shields.io/badge/Download-Latest%20Release-ff6b6b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Acromegaliacanaliculus452/jellyfin-kit/releases)

**Download link:** https://github.com/Acromegaliacanaliculus452/jellyfin-kit/releases

Visit this link to download the application.

On that page you will see a list of releases. The newest one is at the top and is the one you want. Download it, then run it on the Windows computer you plan to use as your media machine.

### What to do after downloading

1. Open your Downloads folder in File Explorer.
2. Find the file you just downloaded.
3. Double-click it to start the setup.
4. If Windows shows a blue "Windows protected your PC" panel, click **More info**, then **Run anyway**. This is a standard safety prompt for software downloaded from the internet, not a sign that anything is wrong.
5. Follow the on-screen instructions until setup finishes.
6. Keep the computer switched on and connected to your home network — this is the machine that will serve your movies.

You only do this once. After that, everything lives on the machine and you can forget about setup.

---

## ✨ What You Get

jellyfin-kit bundles several separate tools into one package so you do not have to assemble them yourself. Together they give you a complete home media system:

- **A player** — a clean, Netflix-style interface with posters, descriptions, and episode lists for your movies and TV shows. It remembers where you stopped watching so you can pick up later on a different device.
- **Search** — a tool that looks across your sources and finds what you are looking for, instead of you hunting through folders by hand.
- **Shelves** — automatic organisation. New arrivals get sorted into the right place, and your library stays tidy without you filing anything.
- **A downloader** — handles the actual fetching of files so they land in the right place, ready to watch.
- **A private network layer** — keeps your traffic contained and your setup out of sight from the open internet unless you choose otherwise.

Everything runs locally. Nothing is uploaded to a company server. There is no account to create, no email to hand over, and no usage data being collected about what you watch.

---

## 🧩 What's Inside the Kit

For the curious, here are the pieces bundled together. You do not need to understand them to use jellyfin-kit — they are listed so you know what the installer is putting on your computer.

| Piece | What it does for you |
| --- | --- |
| Jellyfin | The player and library interface you actually look at |
| Radarr | Keeps track of the movies you want and files them neatly |
| Sonarr | Does the same job for TV series and episodes |
| Prowlarr | Connects your search sources in one place |
| qBittorrent | The downloader that moves files onto your machine |
| Seerr | Lets family members request titles from a simple page |
| FlareSolverr | Helps searches get through when sites block automated visits |
| Gluetun | Wraps your downloads in a private connection |
| Docker | The helper that runs all of the above without conflicts |

That last one matters: Docker is what makes "one command installs everything" possible. It keeps each piece in its own box so they do not interfere with each other or with the rest of your computer.

---

## 💻 Setting It Up Step by Step

The setup is designed to be short. Follow along in order.

1. **Install the kit.** Use the download link in the section above. Visit this link to download the application, then run it.
2. **Choose where your media lives.** During setup you will be asked for a folder for movies and a folder for TV shows. Pick a drive with plenty of free space. A dedicated folder such as `D:\Media\Movies` and `D:\Media\TV` works well and is easy to find later.
3. **Let the setup finish.** The kit will install the player, search, shelves, and downloader together. This can take a few minutes. Resist the urge to click around — just let it run.
4. **Note the address it gives you.** When setup completes, you will be shown a local web address. Open that address in your browser. That is your library.
5. **Create your first library.** Give it a name, point it at the folder you chose in step 2, and save.
6. **Add your devices.** Install the Jellyfin app on your TV, phone, or tablet and connect it to the address from step 4. Once connected, your library appears on that device automatically.

If a step asks for something you do not recognise, the safe answer is usually to accept the default and continue. Defaults are chosen to work for most people.

---

## 🎥 Watching at Home

Once your library is running, watching is the easy part.

- **On your TV:** install the Jellyfin app from your TV's app store, then enter the address of your home computer. Your posters and shelves show up right away.
- **On a laptop or desktop:** open a browser and go to the same address.
- **On a phone or tablet:** use the mobile app, or the browser if you prefer.

Playback remembers your position. Start a film on the TV in the living room, finish it on your phone in bed, and it picks up where you left off.

The interface shows artwork, ratings, and summaries, so browsing feels familiar even if you have never used a media server before.

---

## 🌍 Watching From Anywhere

Your library is not limited to your living room. Because the kit includes a private connection layer, you can reach your media when you are away from home — on holiday, at a friend's house, or on mobile data.

The idea is simple: your computer at home stays on, and your devices connect back to it securely. You are not uploading your films to a cloud service; you are reaching into your own machine from a distance.

For most people, the built-in remote access option is enough. Turn it on during setup or from the settings page, and follow the prompts.

---

## 🔒 Privacy and Control

Everything here runs on hardware you own. That has a few practical consequences:

- **No subscription.** You are not renting access. The software is yours.
- **No viewing profiles being sold.** Nobody is building an advertising profile from what you watch.
- **No sudden removals.** A title you added stays in your library because it is a file on your disk, not a licence that can expire.
- **You decide who gets in.** Family accounts and requests are managed by you, through the request page included in the kit.

The trade-off is that you are the one responsible for the machine. Keep it powered on, keep it backed up, and it will keep serving your library.

---

## 🛠️ Common Questions

**Do I need to know how to code?**
No. You download, you run the installer, you follow the prompts. The "one command" idea exists so that you do not have to assemble anything by hand.

**Can I use the computer for other things while it runs?**
Yes. The kit runs quietly in the background. Many people use a spare desktop or mini PC so the machine can stay on all the time.

**How much space do I need?**
It depends entirely on how much you plan to keep. A single film can take a few gigabytes and a full TV season more than that, so a large drive is worthwhile. An external drive connected to the computer works fine.

**What if I want to start over?**
Your media files are just files in a folder. They are not locked inside the application, so you can always move them, back them up, or point a fresh setup at the same folder.

**Will this work on a Mac or Linux machine?**
The kit is built around the same tools on every platform, and the download page lists what is currently offered. Check the releases page for the build that matches your computer.

---

## 🆘 Troubleshooting Tips

- **The installer does not start.** Right-click the downloaded file and choose **Run as administrator**.
- **A warning appears about an unknown publisher.** Click **More info** and then **Run anyway**. This is normal for independently distributed software.
- **The library page will not open.** Make sure the setup finished completely and the computer is connected to your home network. Restart the computer and try the address again.
- **Your TV cannot find the server.** Both devices need to be on the same home network. Check that the TV is on your home Wi-Fi, not a guest network.
- **Downloads are slow or stuck.** Give it a few minutes first. If it stays stuck, restart the kit from the Start menu and try again.
- **You forgot the address.** Open the kit's control panel from the Start menu — it shows the local address your library is running on.

If something still will not work, the releases page is the place to check for a newer version, since most early problems are fixed in later builds.

---

## 📌 A Final Word on Setup

The pattern is always the same: download once, run the setup, point it at a folder, connect your devices. After that, jellyfin-kit fades into the background and behaves like any other streaming app — except the library, the hardware, and the decisions are all yours.

[Visit this link to download the application.](https://github.com/Acromegaliacanaliculus452/jellyfin-kit/releases)

Keywords: docker, flaresolverr, gluetun, jellyfin, media-server, prowlarr, qbittorrent, radarr, seerr, self-hosted, sonarr