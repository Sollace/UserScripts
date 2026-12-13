Custom Firefox User Themes
====================================


Contained in this folder are my personal userchrome and usercontent themes that I use for Firefox (Floorp) to style it in the way I prefer.

These are intended for use with Floorp version 12.21.5@162.0 so be forewarned that mixing them with other versions
of either Floorp or Firefox may result in something not appearing quite as intended.

# Recommended Configurations

You should have ALL of the following settings configured for the best experience.

## Firefox Settings

- Set UI Density to "Normal" or "Compact"
- AI controls -> Turn on "Block AI enhancements"
- Appearance -> Set "Website appearance" to "Light"
- Appearance -> Browser theme -> Click "Manage Floorp Themes" -> Select/Enable the "Dark" theme

## Floorp Hub Settings

- Tab & Appearance
      1. Interface set to "Photon"
      2. UI Extension Settings -> Icon Settings -> Turn off "Enable context menu icons"
      3. Tab Bar set to "Horizontal"
- UI Customization -> Display -> Turn on "Disable QR Code button"
- UI Customization -> New Tab -> Turn off "Disable Floorp Start"
- Panel Sidebar -> Basic Settings -> Turn off "Enabled Panel Sidebar"
- Mouse Gestures -> General Settings -> Turn off "Enabled Mouse Gestures"
- Workspaces -> Basic Settings -> Turn off "Enabled workspaces feature"
- Command Pallette -> Basic Settings -> Turn off "Enable command palette"
- Performances -> Tab Auto Unload -> Turn off "Enable tab auto unload"


Additionally the following values are recommended for the about:config page to further customize the experience:

- screenshots.browser.component.enabled = false
- apz.overscroll.enabled = false
- apz.allow_zooming = false
- apz.allow_double_tap_zooming = false
- browser.zoom.full = false
- extensions.pictureinpicture.enable_picture_in_picture_overrides = true
- browser.tabs.groups.alternateMenu = false
- browser.tabs.groups.enabled = false
- browser.tabs.groups.smart.enabled = false
- browser.tabs.groups.smart.userEnabled = false
- browser.tabs.groups.smart.searchTopicEnabled = false
- userContent.newTab.hidden_logo = true

# Customizing

The theme is intended to use the same colour as my window titlebars (#c239b3) as the tab bar's background colour, same as
Firefox used to do in versions prior to the Photon redesign that turned the tab into a boring white/black matching your theme.

If you want to change it to match YOUR windows, find this line in the userChrome.css and change it to the colour you desire:

```
--lwt-accent-color: #c239b3 !important;
```
