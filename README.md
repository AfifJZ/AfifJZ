## Hi, I'm Afif

Final-year Software Engineering student at Universiti Malaysia Terengganu (graduating 2027), currently interning at DoubleScape. Based in Malaysia.

Most of my coursework is Java and Spring Boot web apps. In my own time I open up the devices I own and change how they work: I patch the firmware of my MP3 player, and I turned an old phone into a Bluetooth desk panel for my PC.

### Projects

**[echo-mini-firmware-mods](https://github.com/AfifJZ/echo-mini-firmware-mods)**
Patches for the stock firmware of the Snowsky Echo Mini MP3 player (Rockchip RKnano, Cortex-M). I mapped the firmware in Ghidra, wrote a play queue (Play Next, Add to Queue, View Queue with remove and clear) in Thumb-2 assembly, and placed it in code space that I first checked was unused. A navy version of the dark theme recolours 55 images in place. A Python script rebuilds every build from the untouched stock image and fixes the checksum, and 142 tests run the patched code in the Unicorn emulator before anything goes on the player.
`Python` `ARM Thumb-2` `Ghidra` `Unicorn`

**[phonebox-bt-panel](https://github.com/AfifJZ/phonebox-bt-panel)**
Turns a spare Android phone into a desk panel for a Windows PC, connected over Bluetooth only, with no USB cable and no Wi-Fi. The panel app, [PhoneBox](https://github.com/ersinkoc/phonebox), only talks over USB or Wi-Fi, so I wrote a bridge that carries its TCP traffic over one Bluetooth RFCOMM link: an Android app in Java (built without Gradle) and a C# program on the PC. I also added pages for launching PC apps, a deck of macro keys, and full-screen cards for Claude Code and Codex permission prompts. It started on my Redmi 9C, which I stripped of its phone apps with adb and locked down in device-owner mode. I found out the hard way that removing MIUI's Find Device app makes the phone crash-loop at boot.
`Java` `C#` `Android` `Bluetooth` `PowerShell`

**[DigitalMenuSystemDemo](https://github.com/AfifJZ/DigitalMenuSystemDemo)** (final year project)
Restaurant system where customers order by scanning a QR code at the table. Orders go to a kitchen display, staff handle billing, and managers see revenue for each branch. Payments go through Stripe (cards and FPX).
`Java 21` `Spring Boot` `Thymeleaf` `MySQL` `Stripe` `Docker`

**[ShoppingSystemDemo](https://github.com/AfifJZ/ShoppingSystemDemo)** (group project, I led development)
Online shop with product browsing, a cart and order history, with the front end talking to a Java back end.
`Java` `JavaScript` `HTML/CSS`

Smaller ones: [ImageProcessingProject](https://github.com/AfifJZ/ImageProcessingProject) (MATLAB filters for underwater photos) and [SportWebsiteDemo](https://github.com/AfifJZ/SportWebsiteDemo) (UI mockup for an extreme sports community site).

### What I work with

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?style=flat&logo=android&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Ghidra](https://img.shields.io/badge/Ghidra-D52A2A?style=flat)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/afif-zulkifli-41b820409)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:afifj.zulkifli@gmail.com)
