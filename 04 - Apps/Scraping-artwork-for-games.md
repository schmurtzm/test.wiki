
# Scraper

A missing illustration in your game list? CrossMix Scraper can solve that!

Using WiFi, this app allows you to download game covers without even touching your SD card or a computer.  

## Features

- Automatically download covers from ScreenScraper or TheGameDB
- Media type selection (Boxart, 3D, Screenshot, Title Screen, Marquee, Mix)
- Preferred region selection (will give a priority to the covers from your own region)
- Manage ScreenScraper accounts (less errors and faster when registered/logged in)
- Download all missing covers for the selected platform
- Auto conversion and resize of images for the TrimUI Smart Pro
- Find game match even if your rom is not well named thanks to ScreenScraper CRC search


![](./assets/scraper.png)<br /> *Summary screen at end of the scraping*

## Usage

1. Run Scraper App from Apps section

2. Select a platform by pressing A


## Configuration


### Media Preference
Choose the desired kind of media.


| Name        | Preview example                                   | 
| ------------------------- | ----------------------------------- | 
| Box Art                   |![](./assets/scraper_2dbox.png)      | 
| Screenshot - Title Screen |![](./assets/scraper_screentitle.png)| 
| Screenshot - In Game      |![](./assets/scraper_screenshot.png) | 
| Box Art - 3D              |![](./assets/scraper_3dbox.png)      | 
| Wheel                     |![](./assets/scraper_wheel.png)      | 
| Marquee                   |![](./assets/scraper_marquee.png)    | 
| ScreenScraper Mix V1      |![](./assets/scraper_mix1.png)       | 
| ScreenScraper Mix V2      |![](./assets/scraper_mix2.png)       | 


### Region selection
Choose your preferred region. If no media is found for your country code, other countries will be searched as fallback.

### Toggle background Scraping

Allows to download covers in background, which means that you can use your TrimUI Smart Pro while it is downloading your covers.

### ScreenScraper: account settings

Having a screenscraper account set allows faster scraping and less errors. You can set it by editing the file sdcard/System/etc/scraper.json then fill the following fields: screenscraper_username & screenscraper_password


For example:
```json
{
  "screenscraper_username": "JohnDoe",
  "screenscraper_password": "mypasswordd",
  "Screenscraper_MediaType": "box-2D",
  "Screenscraper_Region": "us",
  "ScrapeInBackground": "false"
}
```

### Controls

Press <kbd>B</kbd> to stop the current scraping (it will wait for last scraping end and will display a summary)
Press <kbd>menu</kbd> to for the scraping exit (no summary displayed)
Scraper can be launched from command line too:
`"/mnt/SDCARD/System/usr/trimui/scripts/scraper/scrap_screenscraper.sh" MD`








