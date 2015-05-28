# Limitations
| Current | Platform |	Possible          |
|---------|----------|--------------------|
| Win	  | Mac	     | :heavy_minus_sign: |
| Win	  | Linux    | :heavy_minus_sign: |
| Win	  | Win	     | :heavy_check_mark: |
| Linux	  | Mac	     | :heavy_minus_sign: |
| Linux	  | Linux    | :heavy_check_mark: |
| Linux	  | Win	     | :heavy_check_mark: |
| Mac	  | Mac	     | :heavy_check_mark: |
| Mac	  | Linux    | :heavy_minus_sign: |
| Mac	  | Win	     | :heavy_check_mark: |

The resulting application will be placed in the folder ***dist/***

## Linux
#### Building
```bash
$ grunt dist-linux # 64-bit.
$ grunt dist-linux32 # 32-bit.
```
The dist can be a **deb** or a **rpm** package. For creation we use the tool checkinstall.
#### Running
```bash
$ cd dist
$ ./node-webkit app.nw
```
## Mac
#### Building
```bash
$ grunt dist-mac # 64-bit.
$ grunt dist-mac32 # 32-bit.
```
The dist is **dmg** file. For creation the tools ***hdiutil*** and ***osascript*** are necessary. This works only on a Mac.
#### Running
```bash
$ dist/MacOS64/app.nw/Contents/MacOS/node-webkit
```
## Windows
#### Building
```bash
$ grunt dist-win
```
The dist is only a **.exe** file that is copied together from the sources. This is implemented in a platform independent way.