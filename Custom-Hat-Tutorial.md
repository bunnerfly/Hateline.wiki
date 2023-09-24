 ~ custom hats ~ 

This does require basic knowledge of xml files.

1. Have a hat sprite in `Graphics/Atlases/Gameplay/crown/subfolder`
This is an essential step, as well you kind of need a sprite. These CAN be animated!

2. Create the xml for your hat
All xmls to be used in a hat mod MUST be in Graphics/Sprites.xml, and yes the file name has to be that. This is specifically because of how I get the game to read hats from all mods as Everest auto merges all Sprites.xml files.

3. Set up a basic xml file for your hat
An example of an xml file for a hat
```
<?xml version="1.0" encoding="utf-8" ?>
<Sprites>
  <hateline_examplehat path="crown/examplehat/" start="animationid">
    <Justify x=".5" y="1" />
    <Loop id="animationid" path="hat" delay="0.8"/>
  </hateline_examplehat>
</Sprites>
```
This assumes your hat folder is setup in the path `Graphics/Atlases/Gameplay/crown/examplehat` and the hat image is named `hat00.png`

Things to note:
 - Your sprite ID NEEDS to begin with `hateline_` or the game will not read it and add it to the hats list, this is case sensitive too
 - You can use more advanced xml work to make proper animations! I really hope at least someone tries this
 - You can also in fact, add multiple hats in the same mod, just put another unique sprite ID under the other one.

4. Set up the naming in your English.txt
Your dialogue ID should begin be `HATELINE_HAT_HATNAME` with HATNAME being the name you put after `hateline_` in your xml file.

5. Start up the game and have fun!
This is my personal favorite step :>