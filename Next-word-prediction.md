OptiKey supports the Presage engine, a 3rd party application you can install and use for word completion and next word prediction. It is free and excellent. To use Presage with OptiKey:

1. Install Presage version **0.9.2 32-bit** (specifically "presage-0.9.2~beta20150909-32bit" from [presage-0.9.2~beta20150909-32bit-setup.exe](https://sourceforge.net/projects/presage/files/presage/0.9.2~beta/win32/presage-0.9.2~beta20150909-32bit-setup.exe/download)). **PLEASE DO NOT CHANGE ANY OF THE DEFAULT INSTALLATION OPTIONS - Presage must be installed to the default location and Start menu location**

2. Ensure Presage is running (by default it runs automatically and can be seen in the taskbar in the bottom right as "Presage WCF Service"). If Presage is not running then start it manually; on my machine you would run _C:\Program Files (x86)\presage\bin\presage_wcf_service_system_tray.exe_).

3. If you are using a standard user account, you must run OptiKey as an administrator for presage to work. You may do this by right clicking the shortcut and then clicking 'Run As Administrator'. Alternatively to save the setting, right click the shortcut, click the button "Advanced Properties", and then check 'Run As Administrator'.

4. Start OptiKey and open the Management Studio. Select the  Words tab and then change the 'Suggestion Mode' to 'Presage'.

5. If you are using the latest version of OptiKey (v2.16.0 or later) then you now need to select the desired Presage database .db file. _If you are using an older version of OptiKey skip to step 6._ These are language specific files that Presage uses to generate suggestions. On my machine they are located at _C:\Program Files (x86)\presage\share\presage_. Select the .db file in the OptiKey Management Console by setting the "Location of Presage database .db file" (e.g. the default English database is the database_en.db file):

![Selecting the Presage database file](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Presage_setup.png)

6. If you are using an older verions of OptiKey (lower than v2.16.0, otherwise you can skip this step) then for best performance I recommend that you then edit two of the default Presage settings. You can do this by manually editting the presage.xml setting file (on my machine this is located at _C:\Program Files (x86)\presage\etc\presage.xml_). Find the "<Selector>" section and change suggestions to 11 and repeat suggestions to yes, i.e.

```
    <Selector>
        <LOGGER>ERROR</LOGGER>
        <!-- SUGGESTIONS
	     Controls how many suggestions are returned in each prediction.
        -->
        <SUGGESTIONS>11</SUGGESTIONS>
        <!-- REPEAT_SUGGESTIONS
	     Allow the same suggestion to be offered in subsequent
	     predictions, even if no context change has been detected.
        -->
        <REPEAT_SUGGESTIONS>yes</REPEAT_SUGGESTIONS>
        <!-- GREEDY_SUGGESTION_THRESHOLD
	     Select only tokens whose completion length is greater than
	     the specified greedy suggestion threshold.
	     i.e. If this option is set to 2 and the current prefix is
               "cu", then the word "cub" will not offered as a
               suggestion, because the completion's length is only one
               character long. Tokens "curb" or "cube" or "cubicle" or
               "cucumber" will however be offered, because these
               words' completions are at least 2 characters long.
        -->
        <GREEDY_SUGGESTION_THRESHOLD>0</GREEDY_SUGGESTION_THRESHOLD>
    </Selector>
```


---


**Presage databases (changing the language or selecting an alternate database file):**

Presage supports a few languages by default. The language files are in the presage\share\presage directory (on my machine this is located at _C:\Program Files (x86)\presage\share\presage_). Currently available language databases are en, es and it. There is also an extended English database available for download here: ACAT_DICTIONARY

If you want to use Presage with a new language, or a different language database (such as the extended English dictionary) then you either need to locate a database.db file for your specific language (check the ACAT project on GitHub for other languages), or you can train the database yourself. Instructions are here: https://github.com/Manouchehri/presage/blob/master/FAQ under the section "How can I configure presage to predict in a specific natural language?"
Once you have the database (.db) file then you can select it from the OptiKey Management Console by setting the "Location of Presage database .db file":

![Selecting the Presage database file](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Presage_setup.png)


---

You can find out more about Presage here https://sourceforge.net/projects/presage/files/presage/

N.B. Presage 0.9.1 is also supported.