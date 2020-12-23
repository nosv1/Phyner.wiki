`@Phyner#2797 embed help`⠀

![](https://cdn.discordapp.com/attachments/789218327473160243/791262575265579008/unknown.png)

..p embed edit 791229980326625290 .color .phyner_grey
.title Embed Help
.description What kind of help would you like with embeds?

:pencil2: Creating and Editing
:floppy_disk: Saving and Sending
:clipboard: Copying and Replacing
\s
.field1_name All Embed Commands
.field1_value ```
@Phyner#2797 embed create [set_embed_attributes]
@Phyner@2797 embed edit <message_id> [#channel] [set_embed_attributes]

@Phyner#2797 embed save <message_id> [#channel] [embed_name]
@Phyner#2797 embed saved
@Phyner#2797 embed send [embed_name] [#channel]

@Phyner#2797 embed convert <message_id/embed_name> [#channel]

@Phyner#2797 copy <message_id> [#channel] [#destination]
@Phyner#2797 replace <message_id> [#channel] <replacement_message_id> [#replacement_location]
```

![](https://cdn.discordapp.com/attachments/789218327473160243/791256410394066954/unknown.png)  
![](https://cdn.discordapp.com/attachments/789218327473160243/791256457516548106/unknown.png)

..p embed edit 791233718299656232
.description In simple terms, this is an embed message. This embed has attributes - like title, description, and color. With the `embed create` and `embed edit` commands, you can set virtually every attribute of an embed message.
\s
.field1_name Syntax
.field1_value ```@Phyner#2797 embed create [set embed attributes]
@Phyner#2797 embed edit <message_id> [#channel] [set embed attributes]```
\s
.field2_name Editable Attributes
.field2_value ```
.\zcontent
.\zcolor, .\zcolour << basic colors (red, blue, ...), hexes (c0c0c0), or role ids (789570562804154389)

.\zauthor
.\zauthor_url
.\zauthor_icon_url

.\zthumbnail_url
.\ztitle

.\zdescription

.\zfield#_name
.\zfield#_value
.\zfield#_inline << ex. field2_inline false

.\zfooter
.\zfooter_icon_url```
\s
.field3_name Creating an Embed
.field3_value ```..p embed create .\zcolor red
.\ztitle This Embed has a red stripe.```
\s
.field4_name Editing an Embed
.field4_value When editing an embed, you should feel free to edit your existing `embed create` message and remove attributes as needed. These command messages can get long so nothing will get deleted unless you use `.\zempty` after setting the attribute, like `.description .\zempty` will delete your description.
```..p embed edit 791233718299656232 .\zcolor blue
.\zdescription Previously, the embed's color was red, but now it's blue.
```So, if you were editing the embed above, the title would remain the same, the color would be blue, and there would be a description, too.
\s
.field5_name Special Characters
.field5_value ```
\\zs - space character
\\zz - zero-width character
\\zb - bullet point
```
Using these special characters in your command will insert the actual character into the embed. The \\\zs is probably the most useful as discord trims the beginning and ends of each attribute - removing any regular spaces or blank lines. However, if you use \\zs, discord will only trim up to that point.