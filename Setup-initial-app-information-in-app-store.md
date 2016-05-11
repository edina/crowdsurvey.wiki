# Prerequisites

This tutorial presumes you have:

1. already registered for the Apple Developer Program
- are a team member of the organisation who are distributing your app and have 'admin' credentials
- a local development environment setup for iOS development

# Create new app record in the app store

## Create app id record

1. Go to the Apple Developer Portal [https://developer.apple.com]
- Select 'Account' from the navigation bar  
  ![](/edina/crowdsurvey/wiki/images/setup/01.png)
- Login to your developer account
- Select 'Certificates, Identifiers & Profiles'  
  ![](/edina/crowdsurvey/wiki/images/setup/02.png)
- From the left hand navigation select 'App IDs' from the 'Identifiers' section  
  ![](/edina/crowdsurvey/wiki/images/setup/03.png)
- Click on the '+' button to bring up the 'Register iOS App IDs' screen  
  ![](/edina/crowdsurvey/wiki/images/setup/04.png)
- Fill in the 'Registering an App ID form'  
  ![](/edina/crowdsurvey/wiki/images/setup/05.png)
    - Name: what the name of your app is to be
    - Prefix value: change this to the Team ID
    - Bundle ID: a reverse-domain name style string, i.e uk.ac.edina.AppName
    - Select any app services you want to enable for the app
- Click the 'Continue' button and you will be shown a summary of your submitted information
- If everything seems ok, click 'Register' to complete the app id registration otherwise click 'Back' and ammend your submission
- Finally you'll be displayed a confirmation screen to let you know the app id has been registered, click 'Done' to dismiss this  
  ![](/edina/crowdsurvey/wiki/images/setup/06.png)

## Create new app record

1. Log into iTunes Connect [http://itunesconnect.apple.com]
- Select the 'My Apps' link  
  ![](/edina/crowdsurvey/wiki/images/setup/07.png)
- The screen that loads displays a grid off all of your organisations apps. We want to create a new one so click on the '+' icon in the navigation bar.  
  ![](/edina/crowdsurvey/wiki/images/setup/08.png)
- A drop down list should appear. Select 'New App'  
  ![](/edina/crowdsurvey/wiki/images/setup/09.png)
- The 'New App' form overlay should be displayed, fill it in then click on the 'Create' button
    - Platform: iOS
    - Name: the name you want your app to display in the App Store
    - Primary Language: select 'English (UK)'
    - Bundle ID: select the bundle ID you created in the 'Create app id record' part of this tutorial
    - SKU: just make this the same as your Bundle ID  
  ![](/edina/crowdsurvey/wiki/images/setup/10.png)
- You'll now be taken to the dashboard page for your new app. First we need to add some information to the 'App Information' section (this should already be selected). Most of this form will have been pre-populated with information you have already supplied.  
  ![](/edina/crowdsurvey/wiki/images/setup/11.png)
- Change the localisation of your app to be 'English (U.K.)'  
  ![](/edina/crowdsurvey/wiki/images/setup/12.png)
- Add in EDINA's privacy policy url  
  ![](/edina/crowdsurvey/wiki/images/setup/13.png)
- Change the 'Primary Language' to 'English (U.K.)'  
  ![](/edina/crowdsurvey/wiki/images/setup/14.png)
- Select primary and secondary App Store categories you would like the app to appear under  
  ![](/edina/crowdsurvey/wiki/images/setup/15.png)
- Once you are happy with the 'App Information' click on the 'Save' button.  
  ![](/edina/crowdsurvey/wiki/images/setup/16.png)
- Now we need to set the price of our app. Select 'Pricing and Availability' from the side navigation.  
  ![](/edina/crowdsurvey/wiki/images/setup/17.png)
- From the 'Pricing and Availability' page choose a 'Price' you want the app to be and then click 'Save'   
  ![](/edina/crowdsurvey/wiki/images/setup/18.png)