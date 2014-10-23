### How do I make it work with GMail?
Enter the following information in the account window:

**Account type:** IMAP  
**Account name:** &lt;choose a meaningful name>  
**User:** &lt;your name>@gmail.com  
**Password:** &lt;your password>  
**Server:** imap.gmail.com  
**Port:** &lt;leave blank>  
**Folders:** &lt;leave blank>  
[x] Enable Push-IMAP  
[x] Enable SSL


**Important:** If you have enabled the *2-step verification* on your [google account](https://www.google.com/settings/), you MUST generate an [application-specific password](https://accounts.google.com/b/0/IssuedAuthSubTokens) and use it in the config above, instead of your real password.

### Where do I specify my email client?
Clicking a mail notification popup will open the default mail client specified in `System Settings -> System Info -> Default Applications`.  
If you're a webmail (e.g. gmail) user and want your account to be launched in a browser, please install a tool like [gnome-gmail](http://gnome-gmail.sourceforge.net/).

### Can I haz a permanently visible notification counter in ma top panel?
Yes you can. Just install [this](https://github.com/pulb/mailnag-gnome-shell) (GNOME-Shell) or [this](https://github.com/pulb/mailnag-unity-plugin) (Ubuntu Unity) extension.

### What's the purpose of the "Mark as read" button?
The "Mark as read" button marks the selected email as "read", where "read" means "read by mailnag" (not by your email client). Mailnag does not notify you again about emails that are marked as read, even after a reboot.