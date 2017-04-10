# First post, January 17th

I was inspired by [@MitchellB90's card](https://discussions.udacity.com/t/good-luck-card-app/210362) and [@driesketels.art's post](https://discussions.udacity.com/t/what-makes-a-good-app-great-lets-share-thoughts/210652) about what makes a good app great and his words:

> Would a doctor or psychologist recommend the app because they actually believe it's good for you?    Most apps are rather addictive and not particularly good for your mental health your brains or whatever. For example: There's no psychologist in the world that would recommend a 4 hours/day Facebook treatment for their patients. Yet Facebook is one of the most used apps in the world.

![](http://anna.pm/needahug/screens1.png)
![](http://anna.pm/needahug/screens2.png)

1st image shows how I wanted my app to look, the rest are the screenshots from my phone. 

Before starting this course I had absolutely no knowledge of developing apps for Android, I didn't even know that there was something like Android Studio. 

I wrote some code in Java and when I click the button the text randomly changes. Background color changes too. 

I used [ScrollView](http://stackoverflow.com/questions/6674341/how-to-use-scrollview-in-android/6674387#6674387) because some of the messages are really long, I also decided to [disable landscape mode](http://stackoverflow.com/questions/4885620/force-portrait-orientation-mode) because I don't think this type of app would look good in this mode.

I created some [styles](https://github.com/anna-wro/needahug/blob/master/app/src/main/res/values/styles.xml), learnt that I can make a [style that inherit the other style](http://stackoverflow.com/questions/4252794/multiple-style-values-inside-a-view), used [strings.xml](https://github.com/anna-wro/needahug/blob/master/app/src/main/res/values/strings.xml) file instead of hardcoding the text, [dimens.xml](https://github.com/anna-wro/needahug/blob/master/app/src/main/res/values/dimens.xml) for the dimensions, and [colors.xml](https://github.com/anna-wro/needahug/blob/master/app/src/main/res/values/colors.xml) for the default colors. 

I also found a way to use [semi-transparent background](http://stackoverflow.com/questions/11285961/how-to-make-a-background-transparent-20-in-android) and how to make a [button with rounded corners](http://stackoverflow.com/questions/6054562/how-to-make-the-corners-of-a-button-round). I changed the default [icon](https://developer.android.com/guide/practices/ui_guidelines/icon_design_launcher.html) of the app to my own icon.