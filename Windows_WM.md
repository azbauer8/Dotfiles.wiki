Let me tell you, it is quite difficult to research *Windows*-specific window managers. Google just does not compute. 

## Overview

Using a combination of FancyWM and VirtualSpace for dynamic tiling and virtual desktop management, respectively
- While there are more extensive and Linux-inspired options out there like Komorebi and GlazeWM, I found FancyWM to have the best balance of keybinds and Windows-like mouse support. If I want to just use my mouse to drag windows around and resize them, I can and it's pretty seamless. But I also have the ability to create more complex layouts and quickly jump between spaces with the keyboard. 

[FancyWM Settings](https://github.com/azbauer8/Dotfiles/blob/main/Windows/FancyWM/settings.json)

[Virtual Space Settings](https://github.com/azbauer8/Dotfiles/blob/main/Windows/VirtualSpace/settings.json)

## General Usage:

- using in combination with native virtual desktops (with VirtualSpace for better functionality)
- Using combination of basic mouse and keyboard settings:
  
  Use mouse to drag windows around and between monitors (while holding alt)
  - can also use keyboard to swap windows around
    
  
  Use keyboard for making layouts like horizontal, vertical, stacked, and float
  - can also use toolbar with mouse if lazy
    
  
  Use keyboard to swap desktops and move windows to desktops
  - Task view in taskbar for mouse support but not ideal

## Keybinds

```javascript
// FancyWM //
// using all keybinds without activation shortcut
alt + z : horizontal group
alt + x : vertical group 
alt + v : stack group
alt + q : move window out of group
alt + f : float
alt + wasd : swap window in direction
alt + e : move window to other monitor
alt + tab : change window focus (Windows native)
// VirtualSpace //
alt + # : focus desktop #
shift + alt + # : move window to desktop #
```