# Installing an icon pack from cIPackStore
1. Click File > Get icons   
   ![image](https://user-images.githubusercontent.com/86447165/224905086-12a53e61-dee1-4e80-8929-b4568f8aef6b.png)
2. Select what you want to install, then press Install.   
   ![image](https://user-images.githubusercontent.com/86447165/224905230-e5ce0d35-e789-4648-b5d9-f678141a910d.png)
3. Click Yes.   
   ![image](https://user-images.githubusercontent.com/86447165/224905286-9fe2378e-bd8e-42a4-a74e-c52353a77928.png)
4. If you got this, it is now imported!   
   ![image](https://user-images.githubusercontent.com/86447165/224905370-33d4e2f6-30c3-4cdf-b2a8-66752217692c.png)

# Installing an icon pack from file
1. Click File > Import customIcons Pack
2. Choose the file you want to install, then press OK.
3. Click Yes.
4. If you got this, it is now imported!   
   ![image](https://user-images.githubusercontent.com/86447165/224905370-33d4e2f6-30c3-4cdf-b2a8-66752217692c.png)

# Making an icon pack

You can make your own icon packs and import it to customIcons!

## Prerequisites
* Icons in .ico format
* Notepad
* Minimal knowledge of JSON
* *and a positive attitude*

## Putting the icons
1. Icons should be **.ico**. customIcons won't recognize if it isn't **.ico**.
2. Create a directory called `cI.[your icon pack name here]`.
3. Put all the icons on the directory you made.
   * Note that you should label your icons accordingly on the shown icon, so users can tell it with the others!

## Making the customIconPack Manifest
You need to make a manifest so customIcons can tell it is an icon pack.   
Example code:   
```json
{
  "name": "My cool Windows 11 pack",
  "description": "This is cool.",
  "pack_author": "jbcarreon123",
  "maker": "jbcarreon123"
}
```
Save it as `cIManifest.json` on the directory you made with the icons.

## Compiling
There is no compilation. You just need to zip the folder with Windows' Compress ZIP feature.  
**Zip the folder itself, not the contents, or your file may face some problems.**

**You should have an icon pack ready to import to customIcons!**

## Publishing
https://github.com/customIcon/cIPacks/blob/main/packFolder/README.md