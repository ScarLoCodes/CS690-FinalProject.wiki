## Contents

In this guide, we will go over the following features:

* How to Deploy the App
* Navigating the Home Screen
* Setting Goals
* Logging Activities
* Creating Reminders
* View All Progress
* Generating a Report
* Managing your data

 ## Deployment Guide

 To install the wellness tracker, navigate to https://github.com/ScarLoCodes/CS690-FinalProject/releases/tag/Stable

 Next, download WellnessTracker.zip
 

 Alternatively, you can clone the repo:
 
 first clone or download this repository to your machine.: https://github.com/ScarLoCodes/CS690-FinalProject/

 Next, navigate to the release folder of the project: WellnessTracker/WellnessTracker/bin/Release/net10.0

 This folder contains the latest stable release of the wellness tracker. To run the program, click on or run WellnessTracker.exe

 For instructions on how to use the Wellness Tracker, visit the [User Documentation](https://github.com/ScarLoCodes/CS690-FinalProject/wiki/User-Documentation) in the wiki.

## Navigating the Home Screen

<img width="1353" height="404" alt="image" src="https://github.com/user-attachments/assets/204a8720-82d2-4593-9649-51b1efec9d9c" />


When you first open the Wellness Tracker, you will be greeted by the home screen. The home screen will display 
a brief summary of your current goals and some of your latest activities that you've logged. It will also display any
reminders that you've set. 

The menu on the home screen (and all other menus) can be navigated with the arrow keys. Selections can be made with the space bar or Enter key. The Space and Enter keys are also used to submit responses to questions or inputs.

## Setting Goals

The first time you open the Wellness Tracker, you will have no goals set. To set a goal, navigate to the "Manage Goals" option.

<img width="1343" height="355" alt="image" src="https://github.com/user-attachments/assets/61b37c63-88a0-4754-bfae-4b59ff380ff5" />


This menu displays all current goals and a how close you are to completing them with a percentage and colored graph. From here, you can add, update, or delete goals. Adding a goal will ask you some questions and details about the goal. One option allows you to set the goal to be daily or weekly so that it can refresh after the period ends. Simply follow the instructions on the screen and press Enter or Space to proceed to the next step. Once finished, you will be returned to the Main Menu and your new goal will be included in the Summary.

NOTE: When you set a goal to be daily or weekly, it will refresh on or after the morning of the due date. The program will ask you if you'd like to create a report prior to the refresh.

## Logging Activities

<img width="502" height="149" alt="image" src="https://github.com/user-attachments/assets/c3efe4aa-71df-4818-b491-584ee39a170b" />

To log an activity, Select "Log Activity" on the main menu. In this Activity menu, you have the option to add or delete activities.
By selecting "Add Activity", you will be prompted to select a goal to log the activity with. Simply follow the instructions presented on the screen. Once you are finished, the activity will be logged and progress towards the goal will be added and shown on the summary on the Main Menu.

To delete an activity, select the "Delete Activity" option. Deleting an activity removes it from the goal and removes the progress it contributed towards the goal.

**NOTE: You cannot log an activity without first creating a goal.**

## Creating Reminders

<img width="711" height="153" alt="image" src="https://github.com/user-attachments/assets/f2bb93aa-31ff-4bef-bd7b-6b3877ba19d5" />


Reminders are texts that are displayed at the top of the Main Menu. These can be used to remind you to log activities or other tasks you might need help remembering. 

To set a reminder, select "Manage Reminders" from the main menu. On the reminders screen, you can set or delete reminders. Selecting "Set Reminder" allows you to type in a new reminder. You can have as many reminders as you'd like. Once you are done with a reminder, Select "Delete Reminder" and choose the reminder you'd like to remove.

## View Current Progress

<img width="1330" height="319" alt="image" src="https://github.com/user-attachments/assets/8303e3c1-b702-4a98-908f-88edc4f00445" />

The summary that displays at the top of the main menu is only a summary of all the activities and goals. To view a more complete record,
select "View All Progress" from the main menu. this will display a full summary of all goals and activities currently entered into the application.
You can press any key to return to the main menu once you are finished.

## Generating a Report

The Wellness Tracker features a reporting function to export your goals and activities into a readable text document. 
To generate a report, select "Print Report" from the main menu.

<img width="700" height="196" alt="image" src="https://github.com/user-attachments/assets/2f0467ae-31c3-41e8-b4ab-0fc80a74a287" />


Next, you'll be prompted to select which goals to include in the report. Next, enter the name of the file for your report. Once submitted, the report will be created in the file path of the program.
The produced text file can be opened with Notepad on windows or any other text editing software.

<img width="413" height="300" alt="image" src="https://github.com/user-attachments/assets/a333bb26-868d-404b-9b94-6720e3922a98" />


## Managing your data

To manage your data in the Wellness Tracker app, select the "Manage Data" option from the main menu.

<img width="293" height="153" alt="image" src="https://github.com/user-attachments/assets/1c931ca7-5bca-41d5-9e37-6b8a32c5645b" />

From here, you can save, load, or clear your data for the app.
The app will automatically load your data when you open it and it will automatically save your data when you select the "Exit" option from the main menu.

If you need to backup your data, copy the file named "wellness_data.json" from the app directory to another location on your computer.