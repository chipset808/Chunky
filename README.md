# Chunky
##### Chunky - A Fortnite Mobile-Oriented replacement for Epic Games' CDN service.
The goal of the Chunky service is to be an alternative, or failover for Epics Akamai CDN. While also preserving chunk files, so they are not lost if Epic were to remove them from their services.  
When a client queries Chunky for a manifest, chunkdb, or chunk file, chunky first checks to see if it already exists. If the chunk is not already in the chunk cache or store, it attempts to pull from Epic's own service. If a build or chunky file is not already downloaded, there is minimal performance losses when fetching files from Epic.  
### Connecting to chunky
Connecting is extremely easy. When the client queries `/launcher/api/public/distributionpoints/`, have your backend return the following URL: `https://chunky.ogfn.dev`  
The following is an example of modifying LawinServerV1 to use Chunky.  
`structure/main.js:`
```diff
 express.get("/launcher/api/public/distributionpoints/", async (req, res) => {
     res.json({
         "distributions": [
-            "https://epicgames-download1.akamaized.net/",
-            "https://download.epicgames.com/",
-            "https://download2.epicgames.com/",
-            "https://download3.epicgames.com/",
-            "https://download4.epicgames.com/",
-            "https://lawinserver.ol.epicgames.com/"
+            "https://chunky.ogfn.dev/"
         ]
     });
 })
```
## What versions/platforms are currently supported?
Currently, Android and iOS are the target platforms. At the moment, no plans are in place to preserve or host other platform's data. (See [The Archive](https://thearchive.chipset.lol) for complete Chapter 1 game files for ALL platforms.) Chapter 1 is the only chapter verified to work. After Chapter 1 is complete and archived, Chapter 2 will be next. 
### Platform File Archival Status
iOS: About 95% of Chapter 1 iOS chunks are preserved and returned to the end user. 12.61 is also saved.   
Android: A very limited set of chunks are currently archived.  
There will be a tracker for this in the future. 
