A gacha link is a link that contain your Gacha history in-game (i.e: Genshin Impact, Honkai: Star Rail, Zenless Zone Zero)

The gacha link is comprised with your Auth Key and your Gacha ID, both which expires in 24 hours.

# How to obtain it?

## PC

It's straight forward on PC

Just search for PowerShell in your Windows Search and run it as Admin and run the following command.

Tip: Search for PowerShell and Press `Ctrl + Shift + Enter` and it will open as Admin (UAC Screen may show).

Script to run:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex "&{$((New-Object System.Net.WebClient).DownloadString('https://github.com/studiobutter/gacha-stuff/raw/refs/heads/main/Copy-Menu.ps1'))}"
```

Then run the following instructions that's prompted.

Code is open source and was pull from many sources.

## iOS

Video Tutorial: 

<iframe width="560" height="315" src="https://www.youtube.com/watch?v=WfBpraUq41c" frameborder="0" allowfullscreen></iframe>

1. Download Stream on App Store [here](https://apps.apple.com/app/stream/id1312141691)

1. Open the app, then allow VPN in system preferences (Settings > General > VPN)

1. Install CA (click Sniff Now on Stream App > Install CA > A pop up window will appear and choose allow > Now CA is downloaded)

1. Go to Settings > General > VPN & Device management > Click on Stream Generated CA and install

1. Open any HoYo game you wish to get the Gacha History, open the Gacha screen, stay on that page.

1. Back to Stream App > Choose I've trusted > Tap Sniff Now Button

1. Back to the HoYo game you wish to get the Gacha History and open the Wish history page

1. Wait for page to load

1. Back to Stream App > Stop Sniffing

1. Click Sniff History > Choose a request that ends by .json (to Idenitfy, find a Link that go by `gs.hoyoverse.com`, `webstatic.mihoyo.com`, `public-operation-[game]-sg.hoyoverse.com`, `public-operation-[game].mihoyo.com`)

1. Return to the app you wish to import your history, paste the link and import it.

## Android

Android Method always changing, please head to the support server of the Gacha Tracker for help importing Gacha Links. Alternatively, you can follow the video instruction below

<iframe width="560" height="315" src="https://www.youtube.com/watch?v=CeQQoFKLwPY" frameborder="0" allowfullscreen></iframe>

## Notes

Anything start with `mihoyo.com` are Gacha Logs for China and BiliBili Server, anything start with `hoyoverse.com` are Gacha Logs for Global Server