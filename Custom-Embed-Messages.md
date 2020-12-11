`@Phyner#2797 embed help⠀`

# On This Page
- [What is an Embed?](#what-is-an-embed)  
- [Creating an Embed](#creating-an-embed)  
- [Editing an Existing Embed](#editing-an-existing-embed)  

## What is an Embed?
In this context, an embed is basically an enhanced message. Embeds have attributes such as titles, thumbnails, images, footers, description text, etc. - a more flexible way to display information.  

Some ways embeds are commonly used: display rules, signup posts, important announcements, etc.

### Example of an Embed
![](https://media.discordapp.net/attachments/649014730622763019/786630666765860924/SPOILER_unknown.png?width=434&height=675)

## Creating an Embed
@Phyner embed <create/edit> [message_id]  
.color #980B0D or .colour 980B0D (if not specified, default to current role color)  
.title  
.title_icon \<URL of image>
.title_url 
.description  
.field#_title (should be .field1 or .field2 etc, max is 25 fields)  
.field#_text  
.footer  
.thumbnail \<URL of image>  
.picture \<URL of image> or .image \<URL of image>  

Notes:  
You can hide URLs in text by doing \[text](URL) - e.g. \[Click for google.com](https://google.com) -> [Click for google.com](https://google.com)  
You can only use URLs for images, the pro-strat is uploading to discord and then using the media link as the URL.  
User needs **Manage Message** perms, and Phyner needs **Send Message** perms.  
All URLs should be proper URLs, as in the text should turn blue after typing it, otherwise, an error is thrown.