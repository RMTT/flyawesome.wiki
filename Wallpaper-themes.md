Here is a documentation for choosing or making your own wallpaper themes.

## Choosing from existed themes
First, you can find theme from [WinDynamicDesktop Themes](https://windd.info/themes/). When you download the wallpaper package, you will see a *.ddw file, and it is 7zip format file, just using a 7zip tool to extract it, there is a example using p7zip with YourName package:
```shell
7z x Your_Name.ddw -oYourName
cd YourName
ls
```
Then, you can see a series of image and one json file:
```shell
theme.json  Your_Name_1.jpg  Your_Name_2.jpg  Your_Name_3.jpg  Your_Name_4.jpg	Your_Name_5.jpg
```
If the name of json file of other package is not `theme.json`, please change the name to `theme.json`, and finally, move the folder to you `$HOME/.config/flyawesome/assets/wallpaper` folder, and now, you can using this theme by modifying `theme` filed of wallpaper configuration field on `$HOME/.config/flyawesome/config.lua`

## Making your own themes
To make your own themes, just need some pictures and a json file named `theme.json`, the json file must contain following fields(the default theme `YourName` is a good example):
+ `imageFilename` : String containing the filename of each wallpaper image, with an asterisk (*) substituted for the image number (e.g., mojave_dynamic_\*.jpeg).
+ `sunriseImageList` : Array of numbers listing the image numbers to display throughout the sunrise period (from when the sun is 6 degrees below to 6 degrees above the horizon).
+ `dayImageList` : Array of numbers listing the image numbers to display throughout the day (between sunrise and sunset). They will display in the order you list them, each for the same length of time. If you have 12 images listed and there are 12 hours between sunrise and sunset, each image will show for an hour.
+ `sunsetImageList` : Array of numbers listing the image numbers to display throughout the sunset period (from when the sun is 6 degrees above to 6 degrees below the horizon).
+ `nightImageList` : Array of numbers listing the image numbers to display throughout the night (between sunset and sunrise). The behavior is identical to `dayImageList` which is described above.

> the more detailed information, you can [this](https://github.com/t1m0thyj/WinDynamicDesktop/wiki/Creating-custom-themes)