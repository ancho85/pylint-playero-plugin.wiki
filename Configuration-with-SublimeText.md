# Pylinter usage, step by step:
* Install Pylinter via Package Control (or another way).
* Open $pylintconfigpath/sublime-text-2/Packages/User/Pylinter.sublime-settings with your text editor.
* Locate in the json format the index "python_path" and add the $PlayeroERPfullPath and also the $pylintPlayeroPluginFullPath. Both doesn't include the final slash(/) and are surrounded by quotes.
* Locate "pylint_rc" and add $pylintPlayeroPluginFullPath/config/.pylintrc
* If not yet configured, locate the "pylint_path" and add the full pylint.py path including the filename.
* Locate "plugins" and set to "Playero". This is the plugin's name that must be loaded
* Optionally you can disable some nagging messages with the index "disable", I use this list: [C0304","C0103","W0512","C0301","W0614","W0401","W0403","W0511","W0142","W0141","R0913","R0903","W0212","W0312","C0111","C0103"]

***
### Notes:
* All values must be in json format, so each value is a separate string in a list. (See SublimeText Docs)
* The values starting with the $ symbol must be replaced with your own full path.

## Optional usage of SublimeCodeIntel

* Install SublimeCodeIntel via Package Control (or another way)
* Open $pylintconfigpath/sublime-text-2/Packages/User/SublimeCodeIntel.sublime-settings with your text editor.
* Locate "codeintel_config" index, inside locate "Python" index, and inside "pythonExtraPaths" set one by one all paths of Playero ERP to be included without the final slash(/). Some examples are: $PlayeroERPfullPath/python/python24/Lib/site-packages/linux, $PlayeroERPfullPath/core, $PlayeroERPfullPath/base/records and so on.   
* If you don't get code completion with that configuration, create an index "codeintel_language_settings", subindex "Python" and set "codeintel_scan_extra_dir" to the list of paths as above.

***
### Final Notes:
If any of these files doesn't exist, then create them with SublimeText. Open Menu Preferences, Package Settings, Pylinter (for instance), Settings -- User. 