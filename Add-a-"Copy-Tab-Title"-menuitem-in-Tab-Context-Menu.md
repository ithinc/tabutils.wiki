Paste the following into a text file, save it and import it via "TU Options > Settings > Import...".

```
pref("extensions.tabutils.menu.context_copyTabTitle", true);
pref("extensions.tabutils.menu.context_copyTabTitle.label", "Copy Tab Title");
pref("extensions.tabutils.menu.context_copyTabTitle.accesskey", "T");
pref("extensions.tabutils.menu.context_copyTabTitle.oncommand", "Services.nsIClipboardHelper.copyString(gBrowser.mContextTab.label);");
```
