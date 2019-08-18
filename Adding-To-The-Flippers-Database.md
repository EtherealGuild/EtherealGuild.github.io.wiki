## The Basics
Before you start editing you're going to need a GitHub account, setting that up should be easy. After that you can edit the "Known Flippers Database" page and add a few new lines, these lines will follow the following format, anything in `<these>` is a variable in which you must define.


```
**<username>**
* ID: <player id>
* Date: <current date (mm/dd/yyyy)>
```

## What Is Required?
Getting the username and the date should be extremely easy and are required, however the player id is a little trickier. If you cannot manage to get the player id then feel free to skip it, though this will prevent us from knowing who the user is when they change their name.

## Getting The Player ID
Before doing anything, find a listing from the user on the market, now pull up the developer console, on Firefox and Chrome press F12, on Opera press Ctrl + Shift + I. After that, on every browser, press Ctrl + Shift + C, wait a second and then click on the user's name.

In the developer console you should now see something similar to what I am about to show, this is where you will find the player id.

For this example we have zampa with a player id of 1.
```html
<a data-player-id="1">
     <span class="chat-username">zampa</span>
</a>
```
