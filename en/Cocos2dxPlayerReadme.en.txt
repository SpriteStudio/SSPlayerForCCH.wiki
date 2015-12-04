==============================================================================

  Player Description

==============================================================================

------------------------------------------------------------------------------
* Notice

# Please refer to PlayerReadme_ja.txt for the latest information.

Vertex deformation and color blending might not work correctly linked with
Cocos2d-x version outside of 2.1.3.

------------------------------------------------------------------------------
* Revision History

2013/8/14
  - Supported User Data attribute.
  - Supported to swith frame step method between variable(skipped) and fixed.

2013/7/9
  - Changed the way to construct SSImageList. Use create() instead for the future.

2013/6/25
  - Supported dynamic loading for binary file.

2013/6/7
  - Added workaround for the device which is not available to use custom shader to work properly by disabling color blend.

2013/5/31
  - Supported color blend and vertex deformation.

2013/03/05
  - Changed the precision for the angle to float.
  - Fixed that bug that prevented the scale value from being properly reflected.
  - Made it possible to specify the resource path to load the image with SSImageList.

2012/12/17
  - Added a function to get the XY coordinates of a part.

2012/11/26
  Initial version.



------------------------------------------------------------------------------
# Playback Procedure

Playback requires the SSPlayer.cpp, SSPlayer.h, and SSPlayerData.h files.
These files are used by including and linking them in the user program.

The playback procedure is briefly described.

- Copy the Cocos2d-x Player source to the Classes folder. 
	SSPlayer.h
	SSPlayer.cpp
	SSPlayerData.h

The above are copied.

- Add the above files to the project or makefile.


- Copy the converted .c file in the Classes folder.

- The code to be played is written in the locations to be used.

- The example of implementing in HelloWorldScene.h and HelloWorldScene?.cpp of CClayer that was first created is described. 
- Include SSPlayer.h in HelloWorldScene.h

- Add the following to public in class HelloWorld.

SSImageList* m_SsImageList;
SSPlayer*    m_SsPlayer;


- Add the following near the top of the cpp
 (the hoge portion is the name of the converted animation file.) 

#include "SSPlayerData.h"
extern SSData hoge_partsData;
extern const char* hoge_images[];


- Add the following to bool HelloWorld::init() 
m_SsImageList = SSImageList::create( hoge_images , "images\\" );
m_SsPlayer = SSPlayer::create( hoge_partsData, m_SsImageList);
this->addChild(m_SsPlayer);


See the sample code in the Sample folder for specific playback instructions.



------------------------------------------------------------------------------
# Unsupported Functions

- Palette change

- Settings for parent-child inheritance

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
