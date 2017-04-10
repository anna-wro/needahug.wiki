Now you can write your own name (and it'll still be there after closing the app because of [Shared Preferences](https://developer.android.com/guide/topics/data/data-storage.html#pref) I used in [this](https://github.com/anna-wro/needahug/blob/master/app/src/main/java/pm/anna/needahug/StartActivity.java) file).

![](http://anna.pm/needahug/screens_update.png)

As I said in my previous post, I also added slide animations from [this tutorial](https://kylewbanks.com/blog/left-and-right-slide-animations-on-android-activity-or-view). You can find them in [res/anim](https://github.com/anna-wro/needahug/tree/master/app/src/main/res/anim) and [BaseActivity.java](https://github.com/anna-wro/needahug/blob/master/app/src/main/java/pm/anna/needahug/BaseActivity.java) class that all my Activities extend (it's not my idea, I read about this in the tutorial).

You can download APK from my GitHub repo.

How can I set HugsActivity as a default activity && show StartActivity ("What's your name?") only when there's nothing saved in SharedPreferences?

***

**Edit**: I did it! I just added this code:

    Boolean skipWelcome = mSharedPreferences.getBoolean("SKIP_WELCOME", false);
    if (skipWelcome) {
       String name = mSharedPreferences.getString(KEY_EDITTEXT, "");
       Intent intent = new Intent(this, HugActivity.class);
       intent.putExtra(getString(R.string.key_name), name);
       startActivity(intent);
    }

and set this boolean to true when I was saving the name to SharedPreferences.

[This](http://stackoverflow.com/questions/3588502/android-different-start-activity-depending-on-user-preference) link helped me a lot.