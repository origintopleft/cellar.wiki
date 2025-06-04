## 0.5
✅ Support for indexing, activating and manipulating bottles managed by Steam
  * Bottle name: `steam:<appid>`
  * Description set to app title, as read from appmanifest
  * ✅ Support for multiple Steam library locations

⬜ Support for Valve's Proton  
  * ⬜ Listing and selecting versions installed by Steam
  * ⬜ Listing and selecting versions installed to Steam by the user (`~/.steam/steam/compatibilitytools.d/`, e.g. typical Proton-GE install)
  * ⬜ Possible support for emancipated Proton for environments allergic to Steam (note to self: Proton-GE recommends [umu])

## 0.6
⬜ Better internal work on keeping "what cellar does" separate from "how you interact with it". This is important work for the point below:  
⬜ Qt6 GUI interface  

## >= 0.7
* 0.x releases will focus on a single main attraction (0.5 is Steam, 0.6 is a GUI...) and improvements orbiting it.
* 1.0 will be when cellar is finally at a place where I can consider it a "finished product". But as we all know, finished product software on the internet can still get updates and versions well into the hundreds...

[umu]: https://github.com/Open-Wine-Components/umu-launcher