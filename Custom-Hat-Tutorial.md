 ~ custom hats ~ 

This does require basic knowledge of XML files.

1. Have a hat sprite in `Graphics/Atlases/Gameplay/crown/subfolder`
This is an essential step, as well you kind of need a sprite. These CAN be animated!

2. Create the XML for your hat
The only XML allowed in a Hat mod for Hateline is `Graphics/Sprites.xml`. Exact file name being Sprites.xml is required for how I merge XML files

3. Set up a basic XML file for your hat
Example XML file for a hat
```
<?xml version="1.0" encoding="utf-8" ?>
<Sprites>
  <hateline_hatSpriteID path="crown/hatSubfolder/" start="hatAnimationID">
    <Justify x=".5" y="1" />
    <Loop id="hatAnimationID" path="hatFile" delay="0.8"/>
  </hateline_hatSpriteID>
</Sprites>
```
Keeping track of your hatSpriteID is very important as it will be used later

Things to note:
 - Your sprite ID NEEDS to begin with `hateline_` or the game will not read it and add it to the hats list, this is case sensitive too
 - You can use more advanced XML work to make proper animations! I really hope at least someone tries this
 - You can also in fact, add multiple hats in the same mod, just put another unique sprite ID under the other one.

4. Set up the naming in your English.txt
Your dialogue ID for the hat name should be `HATELINE_HAT_hatSpriteID`. This hatSpriteID comes from your XML file (refer to above)
`HATELINE_HAT_hatSpriteID=Example Hat!`

5. Start up the game and have fun!
(This is my personal favorite step :>)