# Welcome to TRAKMAN! 
TRAKMAN is a Trackmania Forever based server controller, written in TypeScript.  
 

## A bit of background

The point of this project is not to "replace" any other controller existing out there. Since almost all of the popular server controllers that are used are pretty out of date, we like to think that this is just an alternative and modern option that people can choose.  

The project initially started as somewhat of a joke, but as we started bringing it up more often, we figured it might not be a bad idea to try it out and see where it gets us. We started off thinking that we're only going to rewrite/optimize most of XASECO's ways of handling everything, but that didn't turn out to be the case, since XASECO was made a decent amount of time ago, hence it uses some methods which are not too optimal for todays usage. TRAKMAN is different than any other TMNF controller, purely based upon the overall looks, ease of use, and features.

## Features, Changes & Improvements

One of the main different features is the overall look of the UI system, which was done completely from scratch, with custom images and not basic manialinks.  
We've made making and configuring widgets much easier, as they're not solely dependant on XML code, but rather more on built-in controller utilities. Modifying the appearance and placement of existing widgets, as well as adding simple elements to the interface, can be accomplished easily without any programming knowledge. (see the [UI Configuration and Development Tutorial](https://github.com/lythx/trakman/wiki/UI-Development))  

An obvious change is the language that the controller that it's written in, TypeScript, which is way easier to understand and program in than PHP.  

Because of the controllers language, it is much faster than any other existing TMNF controller at the moment and it allows asynchronous code unlike the PHP alternatives.  

It's not necessary anymore to search through multiple files/lines of code to find the right config, because all of the config that is needed to launch the server is stored in the `.env` file.

## Custom plugins

Trakman provides a wide range of utilities specifically designed to simplify the process of plugin development. If you wish to make your own plugins, we advise you to look at the [Plugin Development Tutorial](https://github.com/lythx/trakman/wiki/Plugin-Development).