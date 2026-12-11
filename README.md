## YouTube Downloader

This is a YouTube downloader, it mirrors something like YTD or YTD-Interface however it should be more robust.

## Installation

You can download the app directly from release if you want that. 

You can also download the source code and then build via pip from there. There isn't a requirements .txt file because I forgot to include it (whoops), but the needed libraries are 
- MoviePy
- Pytubefixed
- PyQT6

Then you just need to run:

`pyinstaller --clean -noconfirm UI.spec`

And you will then find the finished .exe file inside a folder called dist.

## Usage 

It's pretty simple, you just copy paste in your link, select video quality or audio quality, a destination for the finished file, and then you just wait! There some extra things in this program, some work, others do not. 

- Playlist downloader, allows you to download full playlists. 
- YouTube Authenticator (enabled by default) does NOT work currently, turn it off. 

## WARNING

This program is VERY CPU and GPU heavy, ESPECIALLY if you are downloading 1080P or above, it will slow down the rest of your computer. Just keep this in mind as you are using it. 