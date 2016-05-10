In order to upload an app to iTunes Connect, please ensure the following:

* You have an active Apple Developer account [Apple Developer Account](https://developer.apple.com/account/#/people/8UFDJCMUH2) 
* You have the latest version of XCode installed
* Your app has been added to [iTunes Connect](https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa)
* You have a physical iOS device attached to your machine (won't be able to perform this process without this)

***

If you have satisfied the above prerequisites, the steps required to upload are as follows:

1. Open your project in Xcode.  Note that if your project uses [CocoaPods](https://cocoapods.org/) (i.e you can see a Podfile in the project root) ensure you open ProjectName.xcworkspace rather than ProjectName.xcodeproj, otherwise Xcode won't pick up on any external dependencies installed with pod.
2. Increment your build number and ensure that the team is set to 'The University of Edinburgh':
   
    [[images/Screen Shot 2016-05-10 at 14.37.16.png]]

3. Build the app on the attached physical device.  This step has be be performed on an unlocked physical device - emulators should not be used.  Click on the 'play' triangle as in the image below to build:
    
   [[images/Screen Shot 2016-05-10 at 13.55.29.png]]  
4. Archive the project by selecting Product > Analyze 
 
   [[images/Screen Shot 2016-05-10 at 14.54.15.png]]
5. The Organizer window should now appear.  If now select Window > Organizer.  The top entry in this window should be the most recent build. Highlight it and select 'Validate'

    [[images/Screen Shot 2016-05-10 at 14.58.12.png]]
6. Ensure that 'The University of Edinburgh' is selected in the next popup window and select 'Choose'

    [[images/Screen Shot 2016-05-10 at 15.00.40.png]]
7. Select Validate to check for any major problems

    [[images/Screen Shot 2016-05-10 at 15.02.59.png]]
8. Assuming validation is successful, select the 'Upload to App Store…' button and choose 'The University of Edinburgh' as above, then select 'Upload'. This step may take a little while.

    [[images/Screen Shot 2016-05-10 at 15.27.42.png]]
9. Login to [iTunes Connect](https://itunesconnect.apple.com/itc/static/login), select 'My Apps' and find your app. Once on your app screen, select the 'Testflight' tab.

    [[images/Screen Shot 2016-05-10 at 15.32.08.png]]
