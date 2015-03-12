Joomla "Articles" are content items within the Joomla system.  You might for instance write a short paragraph about the race in this and then want to embed the results.  To do this you simply include the following tag in the article when you are editing it:
    `{sailwave: filename-without.extension}`

For example if your Sailwave FTP has uploaded a file called **NewYearsDayRace01012015.html** into the folder /results on http://www.example.com you would simply enter:
    `{sailwave: NewYearsDayRace01012015}`
Note that most Joomla sites are hosted on linux servers which are case sensitive.

Note also that your sailwave file **must** have the file extension **.html** all in lower case and not .htm

To make life simpler we have created a Editor Button which will do the work for you.  This will appear below the editor window and when you click it will let you navigate to the file you want and insert the code for it in the editor window for you.  If you have not yet uploaded the file you can simply enter what you would like it to be called in the field.  If the file is not found a message will apear in the article indicating there are no results yet.

You can also embed the code in other Joomla Content from other Components - e.g. JEvents so that when an event has completed the Results are shown within the event detail.


