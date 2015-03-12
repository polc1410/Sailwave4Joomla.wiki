**Pre-requisite** Before you install the plugin you will need to have Sailwave running on a PC, with publish to FTP configured to upload into a folder on your webserver.

Firstly you will need the plugins to install.  There is actually more than one, but they are available packaged together in a single package which is available from [here](https://github.com/polc1410/Sailwave4Joomla/blob/master/Sailwave4Joomla.zip).  The raw code is also available on the [git.hub](https://github.com/polc1410/Sailwave4Joomla) pages.  You are welcome to downloaded it and repackage it if you wish, or indeed to branch the git.hub and do some further development.  If you want me to incorporate any changes into the core code send me a push request and I will take a look.  The package is supplied under the [GPLv2.0 or Later Licence](http://www.gnu.org/licenses/gpl-2.0.html) - that measn you are pretty much free to do whatever you want with the code, but it also means it comes with no promises or warranties.  The code remains mine and Andy's - we retain the copywright but you are free to use it.  If you supply it to anyone else you must supply the soruce code as well.

Installation is relatively simple, as with any other Joomla Plugin or extension you will need to login to the Joomla Administrator pages of your website (usually at http://your.website/administrator) then click on **Extensions / Extension Manager**.

Select the **Upload package file** tab, and then click "Browse" and locate the zip file you downloaded above.  Then click **Upload & Install.**

Now go to **Extensions/Plugin Manager** and type sailwave in the search box.  Each plugin should appear and you should publish/enable both of these.  When you click on the Sailwave Results Plugin you will see two fields:

+ **FTP Folder used by sailwave** which is the folder/directory on your server (relative to the Joomla Hoem Page) where Sailwave will uplaod its results.  e.g. if Sailwave will put your results at http://www.example.com/results you will enter **/results** in this field.
+ **CSS Style** which allows you to apply some specific CSS Style to the results when they are displayed.  Results are inserted into a HTML DIV with the class="sailwave".

