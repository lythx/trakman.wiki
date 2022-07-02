# Welcome to TRAKMAN! 
TRAKMAN is a Trackmania Nations Forever based server controller, programmed in TypeScript.  
 

## A bit of background

The point of this project is not to "replace" any other controller existing out there. Since almost all of the popular server controllers that are used are pretty out of date, we like to think that this is just an alternative and modern option that people can choose.  

The project initially started as somewhat of a joke, but as we started bringing it up more often, we figured it might not be a bad idea to try it out and see where it gets us. Eventually, we started off thinking that we're only going to rewrite/optimize most of XASECO's ways of handling everything, but that didn't turn out to be the case, since XASECO was made a decent amount of time ago, hence it uses some methods which are not too optimal for todays usage.

For us, TRAKMAN is different from any other controller for the game, purely based upon the overall looks, easy of use, and features.

## Features, Changes & Improvements

One of the main different features is the overall look of the UI system, which was done completely from scratch, with custom images and not basic manialinks, as well as being built in and not a seperate plugin.  
We've made making widgets much easier, as they're not solely dependant on XML code, but rather more on built-in controller utilities.  
(see the [UI Development Tutorial](https://github.com/felacek/trakman/wiki/UI-Development) and/or the [Popup Window Tutorial](https://github.com/felacek/trakman/wiki/Popup-Window-Tutorial) as examples.)  

An obvious change is the language that the controller that it's programmed in, TypeScript, which is way easier to understand and program in than PHP.  

Because of the controllers language, it is much faster than any other existing controller at the moment.  

It's not necessary anymore to search through multiple files/lines of code to find the right config, because all of the config that is needed is stored in the `.env` file, and it has some unique properties, like:


- Turning off Dedimania
- Turning off TMX support

### Custom plugins

Making plugins does not require you to make seperate files for each plugin anymore, as multiple commands can be stored in one file, which can be easily imported.

If you wish to make your own plugins, we advise you to look at the [Plugin Development Tutorial](https://github.com/felacek/trakman/wiki/Plugin-Development).