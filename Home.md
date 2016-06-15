# Welcome to the BusinessMonefy wiki!
**BusinessMonefy** is Android application where you can add profit or loss transactions.It stores them in database in order to have the opportunity to check these values in the future.What is more, it makes line chart graphic with these values, where you can see the progress of your company or organisation.It provides the opportunity to save the database to CSV and Excel files.Furthermore, you may upload them to Dropbox.
For line chart drawing I use **MPAndroidChart** library that provides many chart styles and it has amazing animations.For Excel files creation I use Apache POI.I upload the Excel files to **DropBox** throughout the DropBoxApi and once the user is authenticated the application stores user's token in SharedPreferences, so that there is no need to authenticate every time when you want to upload file.For database I use SQLite because it is provided by Android and it is easy to use and I use it in singleton due to the fact that it is simpler to manage the instances because it is only one and it assures that there are no more opened databases than closed
In order to run it, you have to clone this project and import it to Android Studio.Connect your Android smartphone with USB or run the emulator, and then run it.Android Studio will automatically build the project and will execute it on your phone/emulator.

_MainActivity_


<img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-13-13-43.png" width="300" height="500">

* NavigationDrawer, where you have different options, such as upload to Dropbox, save file in CSV or Excel, delete all records and exit 

* <img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-15-10-09-47.png" width="300" height="500">


_TransactionActivity(When it is about loss)_


<img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-13-11-43.png" width="300" height="500">

_TransactionActivity(When it is about incomings)_


<img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-13-10-41.png" width="300" height="500">

_LogsActivity_


<img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-21-47-51.png" width="300" height="500">
* Spinner that allows you to choose the period that you want to inspect <img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-21-47-57.png" width="300" height="500">
* Edit dialog, where you can edit the records if it is wrong <img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-13-13-26.png" width="300" height="500">
* Info dialog, where you can read the hole information for given record <img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-13-13-16.png" width="300" height="500">

_GraphicsActivity_


And again it has spinner for the period, and tabs with viewpager with different filters, for instance : all, incomings and outgoings


<img src="https://github.com/valentinstoqnov/BusinessMonefy/blob/master/WikiImgs/QuickMemo%2B_2016-06-12-21-48-06.png" width="300" height="500">





