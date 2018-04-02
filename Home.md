Welcome to the PyFunceble wiki!

If you want to understand the story behind PyFunceble, I explain it here!
Not interested? Move to the [Table of Content](https://github.com/funilrys/PyFunceble/wiki/Table-of-Content)!

_____________________________________

Please consider **PyFunceble** as the little sister of **_[Funceble](https://github.com/funilrys/funceble)_**. Indeed, I started to write **_Funceble_** months ago but as I wanted to write something helpful and also improve my Bash/Shell skills, I decided to write it in Shell/Bash.

I personally think that **_Funceble_** is great but the reality is that it's not portable as Bash is not supported by Windows (for a non-developer user) and it's hard to program around it as a bash sub-process is always needed.

So the main objective behind **_PyFunceble_** was and is, as the project name suggests, to port **_Funceble_** into Python in order to have a faster, more readable and reusable script/module to check if domains name or IPv4 addresses are still alive.

So you may ask yourself _"what changed and what's new?"_ There's two way to answer that question, the code or algorithm side, and the usage side.

In the usage side, from a terminal, nothing changed. We still return **ACTIVE, INACTIVE and INVALID** and the arguments of the script didn't change. The only thing that changed on that side is that now **PyFunceble** can be imported and used inside another Python script which is just a big improvement and of course awesome. PyFunceble have some powerful features which are not present in Funceble such as the `inactive-db.json` which keep a track on the list of inactive domains so we can retest them over time.

In the code or algorithm side, everything changed. As Python is for sure different from Bash/Shell, the code is for sure different. One example is the way we read and use an array which I found easier in Python rather than Bash/Shell.


On March 13th, 2018 I decided to archive Funceble as I do not have the time to refactor it completely in order to take it to the level of PyFunceble.

So I now recommend the usage of PyFunceble which is maintained day after day when an issue is found by someone or by one of the 50+ Travis CI tests or processes running with PyFunceble every day.

~But if you prefer Bash/Shell over Python, you'll be glad to know that some code improvements I wrote into **PyFunceble** are coming soon into **_Funceble_**.~
