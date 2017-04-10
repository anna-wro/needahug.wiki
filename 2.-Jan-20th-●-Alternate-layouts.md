> You seem to have a more advanced grasp of Android concepts so perhaps you might consider making an alternate layout for landscape mode! If you're interested in giving this a shot check out the [Providing Resources](https://developer.android.com/guide/topics/resources/providing-resources.html#AlternativeResources) documentation :) Not a requirement of course, but maybe something you'd be interested in looking in to.

I did it!

It took me a lot of time, but it think it was worth it.

I made a default landscape style, another for tablet portrait mode (for devices that are more than 480dp wide) and a tablet landscape mode (600dp wide and more). I also decided to increase font size and change some paddings in both "tablet modes". Here's a screenshot of how my resources folder looks now:

![](http://anna.pm/needahug/project_files.png)

and a [link](https://github.com/anna-wro/needahug/tree/master/app/src/main/res) to the files on github.

I also decided to move hugs string array to a separate file ([hugs.xml](https://github.com/anna-wro/needahug/blob/master/app/src/main/res/values/hugs.xml)) and background colors string array to [colors.xml](https://github.com/anna-wro/needahug/blob/master/app/src/main/res/values/colors.xml).

Screenshots from my phone and tablet:

![](http://anna.pm/needahug/alternate1.png)
![](http://anna.pm/needahug/alternate2.png)