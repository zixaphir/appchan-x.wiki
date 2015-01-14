### Why does Appchan X need permission to access data from every website?
This is used to download images from URLs when you click the paperclip icon in the Quick Reply.

### What does 'Appchan X encountered an error while posting. Please try again.' mean?
It means one of the following happened:
* **Most likely**: A connection error with sys.4chan.org happened. 4chan shits itself frequently, so keep trying.
* Another extension, such as NoScript or Adblock Plus, blocked Appchan X from posting. See [below](#why-was-4chan-x-blocked-from-loading-a-url) for details.
* You are using Avast Web Shield, which is known to interfere with image posting.
* A connection error with your network happened.
* The image you're trying to post has ceased to exist.
* **Less likely**: Your IP may have been banned. For technical reasons, Appchan X can't always differentiate between a ban and a connection error. Use the link provided to check your [ban status](https://4chan.org/banned).
* There may be a bug in your browser, Greasemonkey, or Appchan X. Please check that the problem isn't one of the previous issues, and [report it](https://github.com/ccd0/4chan-x/issues). Include the version numbers of your browser, Greasemonkey (if applicable), and Appchan X, and any details necessary to reproduce the bug.

### Why was Appchan X blocked from loading a URL?
This is usually caused by either another extension. To determine the cause, temporarily disable all other extensions, and turn them on one by one until you find the extension responsible.

If you are using **NoScript**, allow the domain of the URL that was blocked.

**Adblock Plus**'s EasyList blocks URLs of the form `.org/adv/`, which causes errors on the /adv/ board. Disable this rule or add an exception for `4chan.org` and `4cdn.org`.

In Chromium or Chromium based browsers, to check if another extension is blocking Appchan X from loading something, look for the message `net::ERR_BLOCKED_BY_CLIENT` in your Javascript console.

### Why is Appchan X asking for permission to show desktop notifications?
You have enabled `Desktop Notifications` in your Appchan X settings, but have yet to allow it in your browser's settings.  You must grant permission individually on `http://boards.4chan.org` and `https://boards.4chan.org` for Appchan X to show notifications there.

If you allow desktop notifications, Appchan X will show notifications
* When someone replies to you
* When the Quick Reply encounters a posting error
* When you are running low on cached captchas while dumping

### How do I make the full board list always expand?
Uncheck `Custom Board Navigation`

<img src=http://i.imgur.com/HWlhvOz.png>

### How do I get always-on image prefetching?
Enable `Replace GIF`, `Replace JPG`, `Replace PNG`, and `Replace WEBM`. These are meant to replace the thumbnails with high quality versions, but they also serve as always-on image prefetching.

<img src=http://i.imgur.com/0Uc3lQS.png>

### Why can't I move my updater and thread stats from the header?
Disable `Updater and Stats in Header`

<img src=http://i.imgur.com/BlkjgAq.png>

### I hate the thread watcher heart icon! How do I get a different one?
```
.watch-thread-link { 
    background-image: url('data:image/gif;base64,R0lGODlhEAAQAJEAAAAAAP///9vb2////yH5BAEAAAMALAAAAAAQABAAAAIvnI+pq+D9DBAUoFkPFnbs7lFZKIJOJJ3MyraoB14jFpOcVMpzrnF3OKlZYsMWowAAOw==') !important;
    opacity: 1 !important;
}
.watch-thread-link.watched { 
    background-image: url('//static.4chan.org/image/favicon-ws.ico') !important;
}
```

### Why is there a blank hidden Questionable mascots category?
Reserved for NSFW mascots that were removed so I didn't have to add the adult content warning on the Chrome Store.

If you want them back, go into mascots section of your settings and use the "Import Mascot" dialog to import this file: [questionable.json](https://raw.githubusercontent.com/zixaphir/appchan-x/master/questionable.json)