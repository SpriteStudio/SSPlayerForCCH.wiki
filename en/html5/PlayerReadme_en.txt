==============================================================================

  Player Description

==============================================================================

------------------------------------------------------------------------------
* Notice

# Please refer to PlayerReadme_ja.txt for the latest information.

------------------------------------------------------------------------------
* Revision History

2012/12/04
  - Made changes so that when an animation terminates is stops on the last frame rather than return to the start frame.

2012/08/31
  - Changed the class structure from one that uses var ins to one that uses prototype.

2012/07/30
  - Added scale specification during playback.

2012/06/20
  Initial version.

------------------------------------------------------------------------------
# Playback Procedure


The procedure for playing a json file output from the tool is described.

- Request and load the Json data, and then create and play the playback object.

- Generate the image list and specify where to load the images.
var imageList = new SsImageList(jsonData.images, "./datas/", true);

- Link the image list and animation data.
var animation = new SsAnimation(jsonData.animation, imageList);

- Generate the script object.
var sprite = new SsSprite(animation);

- Playback to the context.
sprite.draw (context, playback time)


The sample source indicated in the above procedure is located in Samples\simple. See the sample source code for more information.


The samples other than simple in the Samples folder operate on the simple viewer. By adding the -j -o options when running SsToHtml5.exe to convert and copying the converted data to the datas folder, it can be used as a viewer.
Name the converted file out.json.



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
