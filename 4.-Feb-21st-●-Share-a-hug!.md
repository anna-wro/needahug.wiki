I never thought it would be so easy to implement, but after @Alex_234 told me about [Share Provider](https://developer.android.com/training/sharing/shareaction.html) I wanted to give it a try and... now it works. These are literally ALL changes in my code:

    <ImageButton
       style="@style/share"
       android:onClick="SHARE"/>

and in HugActivity.java:

     public void SHARE(View view) {
        String shareHug = mHugTextView.getText().toString();
        Intent sharingIntent = new Intent(android.content.Intent.ACTION_SEND);
        sharingIntent.setType("text/plain");
        sharingIntent.putExtra(android.content.Intent.EXTRA_TEXT, shareHug);
        startActivity(Intent.createChooser(sharingIntent,  getResources().getString(R.string.share)));
    }

![](http://anna.pm/needahug/share.png)

Using ShareActionProvider in response to a button click - [StackOverflow](http://stackoverflow.com/questions/27119857/using-shareactionprovider-with-button-in-layout).