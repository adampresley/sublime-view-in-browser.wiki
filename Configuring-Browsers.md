By default the View In Browser plugin opens files in [Firefox](http://www.mozilla.org/en-US/firefox/). You can of course configure this to open in any browser of your choice. 

## Changing Your Default Browser
The easiest change you can make is to change the browser this plugin uses to view your content. The default option is Firefox, but this can clearly be anything you set it up to be. The View In Browser plugin comes with options to support *Firefox, Safari, Chrome, Chromium,* and *Internet Explorer*. To choose a different browser you will need to override the existing setting.

### Creating the Settings File
To override the plugin's default setting you will need to create a file in your user profile directory and populate it. Don't worry, this isn't as hard as it sounds. The quickest way to do this is to select *Browse Packages...* from the *Preferences* menu. This will open up the Sublime Text package installation directory.

Once there find a folder named *User* and open it. Inside this folder create a new file (if you haven't made one already) and call it **View In Browser.sublime-settings**. For illustration purposes let's say you want your default browser to be Google Chrome. To do this populate this new settings file with the following.

```javascript
{
   "selectedBrowser": "chrome"
}
```

After you save this file you can test your new settings file by pressing *CTRL + ALT + V* and you should see your new settings file open in Google Chrome, assuming you have it installed of course. 

### Supported Browsers
By default the following browsers and installation locations are supported. This list will show you the name of the browser, the location it is expecting to find it, and what name to use in the **selectedBrowser** key in the settings file (see above).

* **firefox**
    * Windows - C:\Program Files (x86)\Mozilla Firefox\firefox.exe
    * OS X - System path
    * Linux - System path
* **safari**
    * OS X - System path
* **iexplore**
    * Windows - C:\Program Files\Internet Explorer\iexplore.exe
* **chrome**
    * Windows - %Local AppData%\Google\Chrome\Application\chrome.exe
    * OS X - /Application/Google Chrome.app
    * Linux - System path
* **chromium**
    * Linux - System path
