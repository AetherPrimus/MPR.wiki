**FREQUENTLY ASKED QUESTIONS**

### **Downloads**
  - **Where do I find the download for MPR?**
    
    <https://github.com/AetherPrimus/MPR/releases/latest>
  - **Where do I download the ROM?**

    Piracy is illegal. Please dump your own ROM.  


    See: <https://wii.guide/> or <https://wiiu.hacks.guide/#/vwii-modding>


### **Visual Glitches**  
  - **When I start the game, I get a flickering prime logo/purple screen.**

    This usually caused by a Dual Core desync. Disabling Dual Core in your game properties will solve it, or enabling Synchronize GPU Thread will reduce it and maintain performance.
  - **Things are disappearing / not loading in.**

    This sometimes happens as your shader cache is generating and goes away after time. It can also be due to your Texture Cache Accuracy slider being set to `Fast`


### **Performance**
  - **The game stutters when I enter rooms.**

    This is usually caused by shader cache generation, but may also be due to not having `Prefetch Custom Textures` enabled.
  - **The audio sounds terrible.**

    This is usually due to low framerate. You may wish to change Graphics Backend or disabling our Post Processing Shader.
  - **Everything lags on the map screen.**

    The map screen is very poorly optimized, lag is common on this screen unfortunately.
  - **Everything lags when I enter/leave water.**

    Much like the map, the water effects are poorly optimized for emulation, lag is common on here unfortunately.


### **Controls**
  - **How do I change visors? aka the + - Buttons don't work**

    By default on MKB, going into Scan Visor is `E + 2`. You can also enable the visor and beam menus in your controller configure screen, if on Wii.
  - **Can I use a controller?**

    Yes! We have a couple defaults you can use, or you can configure your own.
  - **Do you support native controls (Tank on GCN, Wiimote aiming on Trilogy)**

    Yes! PrimeHack controls can be toggled off in `Config` or with our defaults selector.
  - **My mouse doesn't work! Left/Right moves the camera! (Wrong Gamecube version)**

    MPR and PrimeHack only supports Revision 0 and PAL of the GameCube releases.
  - **How do I change sensitivity/invert movement?**

    In your Controllers > Configure Window, under Camera.


### **Miscellaneous**
  - **What platforms is this on? Can I use this on Android or Linux**

    Unfortunately the build MPR is based on to add some of it's enhanced graphics is broken on Linux at this time. Android is not officially supported.
  - **How do I use PrimeHack features such as FoV or Cheats.**

    Increased FoV is in the `PrimeHack GFX` tab of Graphics. Cheats are under `Tools > Cheats Manager`.


### **MPR Questions**  
  - **Why is MPR on ishiiruka? Can I use MPR on Qt/latest Dolphin for x feature.**

    MPR uses Ishiiruka for it's advanced Material Maps, Bump Maps and Cube Map textures. MPR would not look nearly as good without them.
  - **How do I customise my HUD like in the video?**

    You can customise your HUD under the MPR window, in the HUD options.
  - **Can I use this with another texture pack? (e.g HD MKB Hud)**

    Yes. Textures in your `Load` folder will **override** MPR's textures.
  - **How big is the download?**

    PHAZE 1 is 1.5GB.
  - **Can I use the textures for my own project?**

    No. We have chosen to keep our textures proprietary for now, for the sake the project.