In order to search something on a website, the user is given a list of registered websites to choose from. This list is called **providers**.  
In the Configurations view, the user may specify the providers which will be available.  

In the default mode, the *web browser* will be a separated (standalone) window. Now it's also possible to use it attached to Anki Window.  
To do so, use the **Attach to Anki View** option.

> From version 2025.04

The *web browser* may close itself when the user shifts cards, that is, when a new card is shown as opposed to the one which was used for a query.  
This feature may be *enabled* or *disabled* using the configuration **Keep card opened**.  

The config **Always on top** is intuitive. It means that if enabled, when the *web browser* is shown, it remains above everything. This might be useful when editing several notes.  

The config **Use System Browser** disabled the embedded web browser. With this the addons invokes the system web browser instead. Both the provider and the queried term will be used likewise.  

There are 2 **shortcuts** available, which are customizable:

* Show Web Browser menu: It's the same as right click, but it shows the Anki Web Browser only menu 
* Search again, repeating last provider: Skip the *Select a provider* part (See more below)

It's possible to automatically remove/strip some words from the text to be searched. 
These words are specified on **Filter following words** (separated by spaces).  

> From version 3.0

![Config View](https://github.com/ssricardo/anki-web-browser/blob/master/doc/anki-webb-config.png)

**Initial size**: Define the browser window size, when opened for the first time in the session (*From 4.0*)

**Enable DarkReader** refers to a feature to use Dark mode on the browser (still under unstable)