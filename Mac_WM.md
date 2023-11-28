Config files that help me move stuff around faster

Using:

- [Yabai](https://github.com/koekeishiya/yabai/) : window tiling and space managment (SIP disabled)
- [Skhd](https://github.com/koekeishiya/skhd) : keyboard daemon for yabai 
- [Simple-Bar](https://github.com/Jean-Tinland/simple-bar) for [Übersicht](http://tracesof.net/uebersicht/) : menu bar replacement with yabai integration

## Setup Instructions

1. Disable SIP if desired - [instructions](https://github.com/koekeishiya/yabai/wiki/Disabling-System-Integrity-Protection)

   - See [here](https://github.com/koekeishiya/yabai/issues/1863) for list of features that require disabled SIP to work

   - I personally disabled SIP for faster space transitions and managing spaces in simple-bar

2. Install yabai and skhd

   ```bash
   brew install yabai
   brew install skhd
   ```

3. Create config files

   ```  bash
   # create yabairc at ~/.config/yabai
   touch ~/.config/yabai/yabairc
   chmod +x ~/.config/yabai/yabairc
   # create skhdrc at ~/.config/skhdrc
   touch ~/.config/skhd/skhdrc
   chmod +x ~/.config/skhdrc/skhdrc
   ```

4. Edit configs

   - Either copy my configs ([yabairc](https://github.com/azbauer8/Dotfiles/blob/main/Mac/Yabai/yabairc) and [skhdrc](https://github.com/azbauer8/Dotfiles/blob/main/Mac/Yabai/skhdrc), start with a [sample config](https://github.com/koekeishiya/yabai/tree/master/examples), or make your own!

5. Run and start services

   ``` bash
   skhd --start-service
   yabai --start-service
   ```

   Yabai should now be running and working with the keybinds you set with skhd. Running them as a service should also auto-start them at login. 

6. To get the top bar working:

   1.  install Übersicht and run it, enabling all settings it prompts for
   2. open widgets folder (option in menu bar icon) and copy [my tweaked simple-bar widget](https://github.com/azbauer8/Dotfiles/tree/main/Mac/Ubersicht/simple-bar) or the one from the original simple-bar repo
   3. if everything is configured right, it should just start working
   4. you can open the settings for the widget to customize it by clicking the top bar then pressing `cmd + ,`

## Keybinds

```javascript
ctrl + left click drag window
ctrl + right click resize window

opt + f : float
opt + wasd : swap window in direction
opt + tab : change window focus
opt + # : focus desktop #
shift + opt + # : move window to desktop #
```