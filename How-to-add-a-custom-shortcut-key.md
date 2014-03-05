Save the following settings to a text file, and import it via "TU Options > Settings > Import...".

"New Panorama Group": Ctrl+Q
```
pref("extensions.tabutils.shortcut.key_newGroup", true);
pref("extensions.tabutils.shortcut.key_newGroup.key", "Q");
pref("extensions.tabutils.shortcut.key_newGroup.modifiers", "accel");
pref("extensions.tabutils.shortcut.key_newGroup.command", "cmd_newGroup");
```

"Unstack Tab": Ctrl+Alt+U
```
pref("extensions.tabutils.shortcut.key_unstackTab", true);
pref("extensions.tabutils.shortcut.key_unstackTab.key", "U");
pref("extensions.tabutils.shortcut.key_unstackTab.modifiers", "accel,alt");
pref("extensions.tabutils.shortcut.key_unstackTab.oncommand", "gBrowser.unstackTabs([gBrowser.mCurrentTab]);");
```

**Note:** Keyboard shortcuts can be customized using the [Customizable Shortcuts](https://addons.mozilla.org/firefox/addon/customizable-shortcuts/) extension.