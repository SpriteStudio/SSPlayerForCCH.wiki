==============================================================================

  Player Description

==============================================================================

------------------------------------------------------------------------------
* Notice

# Please refer to PlayerReadme_ja.txt for the latest information.

------------------------------------------------------------------------------
* Revision History

2013/8/14
  - Added the code to get User Data information.
    * This does not cover all of the information.

2013/4/25
  - Fixed the problem of an error or warning being issued when textures not used in the animation were included in the data.

2013/3/22
  Initial version.



------------------------------------------------------------------------------
# Playback Procedure


- Add SsPlayer.lua to the script.
require('SsPlayer')


- Add the converted lua file. (Assumes that robo_04.lua is in data\samples\robo.)
require('data.Samples.robo.robo_04')

- Generate the SsPlayer object
local ssplayer = SsPlayer.new()

- Register the animation to be used
- Here, the image is loaded and stored internally
Also, where the image file is loaded is specified at the same time.
ssplayer:addAnimation( robo_04_animation, robo_04_images, "data/Samples/robo/" )

- Generate the animation object
The returned object is treated as a Display Object
local robo = ssplayer:newObject()

- Set the animation to be played
robo:setAnimation( robo_04_animation )

- Start animation playback
robo:play()


See the sample code in the Sample folder for specific playback instructions.
The Sample\simple code is supported by the description above.



------------------------------------------------------------------------------
# Unsupported Functions

* Vertex transformation

* Color blending

- Palette change

- Settings for parent-child inheritance

- Get user data

- Sound parts

- Collection detection parts



==============================================================================
Web Technology Corp.
http://www.webtech.co.jp/
Copyright(C) 2003-2013 Web Technology Corp.
==============================================================================

* SpriteStudio and Web Technology are the registered trademarks of Web Technology Corp.
* Other product names are registered trademarks or trademarks of their respective companies.

[End of TEXT]
