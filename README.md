# DPaint.js
Webbased image editor modeled after the legendary [Deluxe Paint](https://en.wikipedia.org/wiki/Deluxe_Paint) with a focus on retro Amiga file formats.
Next to modern image formats, DPaint.js can read and write Amiga icon files and IFF ILBM images.

![DPaint.js Logo](./_img/dpaint-logo.png?raw=true)

Online version available at https://dpaint.app

![DPaint.js UI](./_img/ui.png?raw=true)

## Main Features
 - Fully Featured image editor with a.o.
   - Layers
   - Selections
   - Masking
   - Transformation tools
   - Effects and filters
   - Multiple undo/redo
   - Copy/Paste from any other image program or image source
   - Customizable dither tools
   - Color Cycling
   - Frame based animation
 - Heavy focus on colour reduction with fine-grained dithering options
 - Amiga focus
   - Read/write/convert Amiga icon files (all formats)
   - Read and write IFF ILBM images (all formats including HAM6, HAM8, SHAM and 24-bit)
   - Read and write IFF ANIM files (Amiga animation format)
   - Read and write directly from Amiga Disk Files (ADF)
   - Embedded Amiga Emulator to preview your work in the real Deluxe Paint.
   - Limit the palette to 12 bit for Amiga OCS/ECS mode, or 9 bit for Atari ST mode.
 - Deluxe Paint Legacy
   - Supports PBM files as used by the PC version of Deluxe Paint (Thanks to [Michael Smith](https://github.com/michaelshmitty))
   - Supports Deluxe Paint Atari ST compression modes (Thanks to [Nicolas Ramz](https://github.com/warpdesign))

## Free and Open
It runs in your browser, works on any system and works fine on touch-screen devices like iPads.  
It is written in 100% plain JavaScript and has no dependencies.  
It's 100% free, no ads, no tracking, no accounts, no nothing.  
All processing is done in your browser, no data is sent to any server.  

The only part that is not included in this repository is the Amiga Emulator Files.
(The emulator is based on the [Scripted Amiga Emulator](https://github.com/naTmeg/ScriptedAmigaEmulator))

## Building
DPaint.js doesn't need building.  
It also has zero dependencies so there's no need to install anything.  
DPaint.js is written using ES6 modules and runs out of the box in modern browsers.  
Just serve "index.html" from a webserver and you're good to go.  

There's an optional build step to create a compact version of DPaint.js if you like.  
I'm using [Vite](https://vitejs.dev/) for this.  
For convenience, I've included a "package.json" file.  
open a terminal and run `npm install` to install Vite and its dependencies.
Then run `npm run build` to create a compact version of DPaint.js in the "dist" folder.

## Documentation
Documentation can be found at https://dpaint.app/docs/

## Running offline
Dpaint.js is a web application, not an app that you install on your computer.
That being said: DPaint.js has no online dependencies and runs fine offline if you want.
One caveat: you have to serve the index.html file from a webserver, not just open it in your browser.  
A quick way to do this is - for example - using the [Spark](https://github.com/rif/spark/releases) app.  
[Download the binary](https://github.com/rif/spark/releases) for your platform, drop the Spark executable in the folder where you downloaded the Dpaint.js source files and run it.
If you then point your browser to http://localhost:8080/ it should work.    
But any webserver will do, you can also use the one built into Python for example.  ( `python -m http.server` )
Or - if you have the node.js runtime installed - you can use packages like:  
 - serve: `npx serve` in the DPaint.js folder 
 - http-server: `npx http-server` in the DPaint.js folder

If you are using Chrome, you can also "install" dpaint.js as app.  
![image](https://github.com/user-attachments/assets/fa4a1e8b-4e45-4fe1-9d77-8b1e3364e867)  
It will then show up your Chrome apps and work offline.  


## Contributing
Current version is still alpha.  
I'm sure there are bugs and missing features.  
Bug reports and pull requests are welcome.

### Planned Features
Planned for a future release if there's a need for it.
  - Support for non-square pixel modes such as HiRes and Interlaced
  - PSD import and export
  - SpriteSheet support
  - Commodore 64 graphics modes
  - Animated Brushes
      
## Browser Quirks
Please note that the **Brave** browser is using "[farbling](https://brave.com/privacy-updates/4-fingerprinting-defenses-2.0/#2-fingerprinting-protections-20-farbling-for-great-good)" that introduces random image noise in certain conditions.
They claim this is to protect your privacy.
Although I totally understand the sentiment, In my opinion a browser should not actively alter the content of a webpage or intentionally break functionality.  
But hey, who am I to speak, it's a free world.
Just be aware that if you are using Brave, you will run into issues, so please "lower your shields" for this app in Brave or use another browser.

## Color Cycling
Dpaint.js supports Color-Cycling - a long lost art of "animating" a static image by only rotating some colors in the palette.
See an example here:  


https://github.com/user-attachments/assets/427bbecc-d38f-4120-ba0d-83c7f1249722



[Open the layered source file of the above image directly in Dpaint.js](https://www.dpaint.app/?file=gallery/2026/the-vision-layered.json&play=true)




### Import a completed image result

Open a PixelDojo or PixelRouter image job JSON file. Confirm the displayed host to download the first image directly without cookies or a proxy. No API key is needed. If browser access is blocked, save the image locally and open it instead.
