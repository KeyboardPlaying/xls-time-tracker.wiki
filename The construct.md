# What is the construct?

The time tracker is an Excel sheet but an Excel sheet is a binary. Git is better designed for text files, which an Excel file can be turned into, but editing an Excel file is easier using the software it was designed for.

The construct is just a tool to switch to and fro between the text files version (for pushing to Github) and the binary version (for easy editing).

![The construct](https://raw.githubusercontent.com/KeyboardPlaying/xls-time-tracker-construct/master/doc/screenshots/construct.png)

You can download it via the link in the sidebar, to the right of this page.

# How do I use it?

## Running it

The construct is a runnable jar. It requires you to have **:coffee: Java 7** or higher on your path. Double-clicking it should do the trick.

If you have problems with the double click, you can run the following command:

```shell
java -jar timetracker-construct.jar
```

:bulb: You can put the jar inside the directory without risk. Keeping all in one place will make things easier.

## Using it

1. Set the directory you cloned the [xls-time-tracker] project to. You can type it into the text field or click the ![Folder][icon-search-folder] button.
2. Click the ![Construct][icon-construct] `Construct` button to build the `tracker.xlsx` file from the files in `xlsx_deconstructed` (after a `git pull` for instance) or ![Deconstruct][icon-deconstruct] `Deconstruct` to go the other way (before a `push`). Just make sure there are no file locked before clicking (you typically want to close the Excel file).
3. _Presto!_

## Sweeping after it

If you are done contributing, you may wish to click ![Clear prefs][icon-clear-prefs] `Clear prefs` before closing the construct one last time. This will remove the path to the project it has stored in [your preferences](https://docs.oracle.com/javase/7/docs/technotes/guides/preferences/index.html). Small gain but if you are a maniac wanting to keep your machine clean, here is the way.

# Contributing

The tracker is not the only thing you can contribute to.

You can head to the [xls-time-tracker-construct] repository to fork it if you want to enhance it (or adapt it to your own needs). The code is under [MIT license](http://opensource.org/licenses/MIT), so feel free.

[xls-time-tracker]: https://github.com/KeyboardPlaying/xls-time-tracker
[xls-time-tracker-construct]: https://github.com/KeyboardPlaying/xls-time-tracker-construct
[icon-search-folder]: https://raw.githubusercontent.com/KeyboardPlaying/xls-time-tracker-construct/master/src/main/resources/org/keyboardplaying/construct/ui/icon/tango/16/action-search-folder.png
[icon-construct]: https://raw.githubusercontent.com/KeyboardPlaying/xls-time-tracker-construct/master/src/main/resources/org/keyboardplaying/construct/ui/icon/tango/16/action-construct.png
[icon-deconstruct]: https://raw.githubusercontent.com/KeyboardPlaying/xls-time-tracker-construct/master/src/main/resources/org/keyboardplaying/construct/ui/icon/tango/16/action-deconstruct.png
[icon-clear-prefs]: https://raw.githubusercontent.com/KeyboardPlaying/xls-time-tracker-construct/master/src/main/resources/org/keyboardplaying/construct/ui/icon/tango/16/action-clear-prefs.png
