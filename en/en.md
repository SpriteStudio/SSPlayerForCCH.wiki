==============================================================================

# SpriteStudio Player For Cocos2d-x/CoronaSDK/HTML5 v1.0.6

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## Introduction

This software package contains a converter to use ssax files exported from
[SpriteStudio](http://www.webtech.co.jp/eng/spritestudio/) on Cocos2d-x / CoronaSDK / HTML5 and a player program to play data exported by the converter.

## Notice

- Web Technology will not update this software.
- You can modify and use this software as you like.
 - Please confirm [the license agreement](https://github.com/SpriteStudio/SSPlayerForCCH/blob/master/LICENSE) before you use.
 - Refer to [How to build converter](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%89%8B%E9%A0%86) if you want to modify the converter.
- There is a [new player for Cocos2d-x](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/Cocos2dx).  
  This new version supports new OPTPiX SpriteStudio 5 features and will be up-to-date, so please use the version unless you have any special reason.  
- SSAX files earlier than version 4 are not supported for input.

## <a name="ss5_to_player">Steps to export from OPTPiX SpriteStudio 5 to SSPlayer

### Configuration

1. Go to "File" menu -> "Project Settings..."  
 1-1. Go to "Export" page -> "Animation data format" and select "SSAX".  
 1-2. Go to "Compatibility" page.  
  1-2-1. Check "Limit to Ver.4 compatible functions".  
  1-2-2. Select a Player in the followings which you use in "Playback target platform".  
   - SSP for Cocos2d-x
   - SSP for Corona SDK
   - SSP for HTML5
2. Push OK button.

Please take a look at the <a href="https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/" target="_blank">compatibility sheet</a> between SpriteStudio 5 and SSPlayer for ~

### Export

1. Select "Export" via Project menu.
1. Select animations you want to playback.
1. Specify Export folder and push OK button.

### Convert

1. Convert .ssax file.
  For more information, see [How to convert](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9).  
  If you have already used with another animation format, see [here](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9#optpix-spritestudio-5-%E3%81%AE%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3).  

### Playback

1. On player program, specify the animation data and playback it.  
  For more information, see the description below which you use.  
 - [Cocos2d-x](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/en/Cocos2dxPlayerReadme.en.txt)
 - [Corona SDK](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/en/CoronaPlayerReadme.en.txt)
 - [HTML5](https://github.com/SpriteStudio/SSPlayerForCCH/wiki/en/HTML5PlayerReadme.en.txt)

## File structure

```
There are three folders: Cocos2dx, CoronaSDK, and HTML5. They each contain the following folders.

Converter/
  bin/
    The converter.
    mac win  Each folder has an executable file.

Player/
  Source and header file group to play animation data exported by the converter on the user program.

Samples/
  Contains sample data and examples of incorporating in the user program.
```

## <a name="about_sample">About Sample data

Samples folder contains the data for an each player.
```
Cocos2d-x/

  c/     Using "C language table" format.
  ssba/  Using .ssba binari format.

CoronaSDK/

HTML5/
  Using .json format and rendering with HTML5 canvas.

EditableData/
  Source animation data for an each player sample.

  ss5_projects/
    OPTPiX SpriteStudio 5 project files.
  ssax/
    SSAX files exported from projects inside ss5_projects folder.
    They are converted to an each player format.
```
### Notes

All of sample data are converted with v1.0.6 converter.  
Therefore, if you want to playback sample on other version, you need to reconvert the source data with the version you want to use.  
Source data are inside "EditableData" folder.  

## About Pull Request

Pull Request is always welcome!  
You do not need to make an issue before you request, instead of it, please write a comment about changes when you commit.

## <a name="_inquiry">Inquiry
[](注意："inquiry" doesn't work as anchor so added "_")

### <a href="https://github.com/SpriteStudio/SSPlayerForCCH/issues" target="_blank">Please look into the FAQ to find out the same issue.</a>
<a href="https://github.com/SpriteStudio/SSPlayerForCCH/labels/question" target="_blank">Show questions only in Issues.</a>  
<a href="https://github.com/SpriteStudio/SSPlayerForCCH/labels/bug" target="_blank">Show bugs only in Issues.</a>  
<a href="https://github.com/SpriteStudio/SSPlayerForCCH/labels/request" target="_blank">Show requests only in Issues.</a>  
Please write a comment if you have some additional information when you find the same issue.

### How to post a question/bug report/request.

#### **Please read the followings before you post.**  
  - (IMPORTANT)About subject  
  The all of contents you post are public and anybody can see it.  
  Therefore, please be careful to post personal and/or secret information.  
  - Your GitHub account is required to post an issue.
  - If you don't have your account, create your account referring to <a href="https://git-scm.com/book/en/v2/GitHub-Account-Setup-and-Configuration" target="_blank">GitHub Account Setup</a>.
  - About the other players, tools, visit <a href="https://ssl.webtech.co.jp/form/inquiry_spritestudio_en_parse.php" target="_blank">here</a>.

#### Steps To Post  

1. Write a summary in "Title" with version number (e.g. v1.2.3) at the beginning.
2. Write a description in "Leave a comment".
3. Push [Submit new issue] button to finish.

<a href="https://github.com/SpriteStudio/SSPlayerForCCH/issues/new" target="_blank">Create a new Issue</a>.

Please be patient and wait for a while until support person gives an answer to you.

#### With an attachment

Send an email to Web Technology Support address `github-spritestudio@webtech.co.jp` with a file attachment.

<a href="mailto:github-spritestudio@webtech.co.jp?subject=[SSPlayerForCCH]Inquiry&body=Issue%20URL:%0d%0a*Please copy and paste the issue URL after you post.">Click here to open your mailer.</a>  

- **Please make sure that "To" address equals the above address.**
- **If the attachment contains important data, please zip it and send us the password separately.**

## <a name="acknowledgement">Acknowledgment
- CCSpriteBatchNode support is provided by L.T.SOFTWARE.

==============================================================================

Web Technology Corp.  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio and Web Technology are the registered trademarks of Web Technology Corp.
* Other product names are registered trademarks or trademarks of their respective companies.