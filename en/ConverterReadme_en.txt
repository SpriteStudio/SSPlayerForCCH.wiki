==============================================================================

  Description of Shared Converter for SpriteStudio Player/Cocos2d-x and CoronaSDK/HTML5

==============================================================================

------------------------------------------------------------------------------
* Notice

# Please refer to ConverterReadme_ja.txt for the latest information.

------------------------------------------------------------------------------
* Revision History


1.0.2 (2014/1/20)
- [corona] Option"-o" Fixed a bug when using the optional.(problem "-m-n" does not work)
- [corona] Modified the behavior of the command options.(-n)
- [corona] Corona converter was modified to output a NULL part in the standard.　(-u disenable.)

1.0.1 (2013/12/9)
- [cocos] Added the batch drawing.(class SSPlayerBatch)
- [cocos] Fixed the bug of flip(w/h) flag.
- [cocos] Added a version check of data.

1.0.0 (2013/11/15)
Improvements
- Added an alpha blend mode value to refer it by the players.
  The value is stored in alphaBlend field of SSPartData struct.
- Added NULL part information with X/Y position, scale, rotation and so on.
  * Cocos2d-x player only supports to refer them.
- [cocos] Supported BatchNode.
- [cocos][corona] Added the version of converter into the output file as a comment.
- [cocos] Supported additive blend.
- [corona] Supported alpha blend types other than mix, but some operations are not completely same as SpriteStudio.

Fixes
- Callback invokes even if "data->flag" field equals zero in user data.
- [corona] Underlying memory leaks.
- [corona] Pause doesn't work properly.

0.8.16 (2013/10/2) 
- [corona] Separated User Data array from frame data and also changed its form to associative array due to fixing a bug while converting to JSON.

0.8.15 2013/9/13
- [corona] Added an option to repeal suffix to the name of an animation table. ( -n )
- [corona] Added an option to treat output source code (.lua) as a module. ( -m )
- [corona] Supported User Data.

0.8.14 (2013/8/14)
- [cocos] Supported User Data.

0.8.13 (2013/7/22)
- Fixed an issue that hermite/bezier interpolation for Z rotation processed wrong caused by refering angle value as degree unit.

0.8.12 (2013/8/8)
- [cocos]Added an necessary file. (ssShader_frag.h)

0.8.12 (2013/7/15)
- Fixed an issue that attributes must be affected do not inherit to grandchildren.

0.8.11 (2013/7/5)
- Fixed an issue that opacity is not inherited.
- Fixed an issue that individual inheritance setting is not applied correctly.
- [cocos] Changed default output file format from C source to binary. (with -c to output C source)
- [cocos] Fixed an issue that color blend is not applied constantly.

0.8.10 (2013/6/25)
- [cocos] Added binary file support. (with -b option to output)

0.8.9 (2013/5/31)
- [cocos] Supported color blend and vertex deformation.

0.8.8 (2013/5/13)
- English version of Help.

0.8.7 (2013/4/26)
- Fixed the bug that caused animated parts that started after Frame 1 to be displayed before that frame.

0.8.6 (2013/4/25)
- Made changes so data will not be exported if the X or Y scale value is 0.0.
   (Previously, data was not output when both X and Y were 0)
- [corona] Improved the conversion process for the case when no image was used.

0.8.5 (2013/4/17)
- Made changes so the cause of an error is returned as the result code when an error occurs during conversion.

0.8.4 (2013/4/5)
- Fixed the bug that forced the application to close when including a part with an animation that started from a frame that wasn't frame 0.

0.8.3 (2013/3/28)
- Fixed the bug that prevented scale values of a parent from being inherited by the child.
- Revised to prevent hanging even when the ssax CurveType is an illegal value.
- Fixed the bug that caused the display position to be off when the parent flip value was inherited.
- Fixed the bug that caused abnormal termination when converting frames for which the parent was hidden.

0.8.2 (2013/03/05)
- Fixed the bug that prevented the key frame value last entered from being reflected through the last frame.
- Fixed that bug that prevented the reference origin X and Y offsets from being properly reflected.
- Fixed the bug that prevented the fps set in the export data from being reflected.
- Fixed the bug that caused hidden parts to be displayed.
- Made changes so that root parts and completely transparent parts are not exported.
- Mac version: Fixed the bug that prevented path names with a "\" in the <Image> tag from being correctly recognized.

0.8.1 (2013/02/22)
- Fixed the bug that caused stoppage when loaded a ssax file that did not have an Attributes tag.

0.8   (2012/12/17)
- Added support for reading and writing files encoded with UTF-8 and ShiftJIS.
  
0.02  (2012/12/05)
- Created a Mac version converter.
- Added support for wildcards.
- Reduced the export data size.

0.01  (2012/11/26)
  Initial version.



------------------------------------------------------------------------------
* Usage

SSCONV  -i InputFilename1(.ssax)[, InputFilename2...] [ReferenceFileList(.ssf)] [-o OutputFile]

The filename of the convert (SsToCocos/SsToCorona/SsToHtml5) to be used is entered in SSCONV.
Replace with the converter to be used.

# About the .ssax file

When using data created with SpriteStudio4, be sure to check the
   Export data for SpriteStudioPlayer for Unity 3D
box in the options when saving SSAX.

When saving with OPTPiX SpriteStudio, there will be no problems when exporting in SSAX format.

When an .ssax file that has been exported in this way is specified for input, the .ssf file described below is unnecessary because the image files listed in the <ImageList> tag in the file are used as the reference file list.

# About the .ssf file

  The .ssf file is created by exporting SpriteStudio4 file -> file list.
  The exported element can be just "Image."

# About the output file

The file to be output to the current folder is shown below.

Example:

For the following, outfile.ssba(Sprite Studio Baked Animation) is exported:

SsToCocos2d -i test1.ssax test2.ssax -o outfile

If "-o outfile" is omitted, test1.ssab and test2.ssab are exported.

This file contains the reference image file array and animation data array.

The exported file format is decided by converter which you use and some options.

- SsToCocos2d  .ssba, .c(C source file. with -c option)
- SsToCorona   .lua
- SsToHTML5    .js .json(with -j option)

Note: If an output file already exists, it is overwritten unconditionally.

* Options

- Encoding specification method

  UTF8/UTF8N/SJIS is specified with the -e or -encoding option.

- Miscellaneous

  Input SSCONV or SSCONV --help at the command prompt and press enter to see the version number and descriptions of the usable options.

* About playback methods

See the documentation for each player.



==============================================================================
Web Technology Corp.
http://www.webtech.co.jp/
Copyright(C) 2003-2013 Web Technology Corp.
==============================================================================

* SpriteStudio and Web Technology are the registered trademarks of Web Technology Corp.
* Other product names are registered trademarks or trademarks of their respective companies.

[End of TEXT]
