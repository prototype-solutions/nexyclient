## prototype.solutions -=- https://discord.gg/gSSbbdBh3K

<h1 align="center">NexyClient patched</h1>
lightly obfuscated, might post the transformers for Naruumi later

**download: https://mega.nz/file/rnQgTbrL#jT_EfuYoskMEWPokQC0rJDvkvfq-HvhFrXW5Iq_hR8w** <br/>

# reasons
pure shitcode, stealing code and vibecoding (especially on the prot)


# notes

1. download the client [here](https://mega.nz/file/rnQgTbrL#jT_EfuYoskMEWPokQC0rJDvkvfq-HvhFrXW5Iq_hR8w)
2. put the folder into `C:\Nexy\client` (for example should be located at `C:\Nexy\client\1.16.5.jar` and etc.)
3. run `run.bat`

# modifying java path, ram allocation
1. open `run.bat` in any editor
2. for ram - change `-Xmx6G -Xms6G` values
3. for java path - change `javaw` to `C:\Nexy\client\runtime\bin\javaw.exe` or your desired path

# clickgui rshift to open as always

![image](https://github.com/prototype-solutions/nexyclient/blob/main/QDRyZiC.png?raw=true)


# credits:
- braindead security engineer which tried to protect this but failed miserably (no custom java without fabric?? ass obfuscation??)
- great pastebin auth in package DickRecode.utils.drag and package net.minecraft.client.gui.fonts.providers (renaming and moving the class around doesnt help to protect your auth btw) which can be bypassed just by replacing exit call with return
- dropbox for letting me download the source code without needing to buy anything (themida wont carry you)
