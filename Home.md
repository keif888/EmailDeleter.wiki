# Welcome to the Email Deleter wiki!

This is a fairly simple program.  
It starts up with a menu that allows Connect and Exit.  

![image](https://github.com/user-attachments/assets/3bf3e8da-4caa-40b9-a214-9be5fa09798d)


## Exit

Self explanatory, it exits the program.  

## Connect
Connects to your IMAP email provider.  
The following image shows the settings for outlook.com.  
![image](https://github.com/user-attachments/assets/f22a368d-08eb-4d45-952f-503724b549a1)  
When you hit OK, your system browser will be used to perform the OAUTH2 authentication and authorisation.  
The 1st time you run the app, you will be prompted (after choosing your account) to allow access as follows:  
![image](https://github.com/user-attachments/assets/fd389258-0075-4cd8-8279-3c5eade2fff1)  


If you are using clear text authentication, then configure it like this:  
![image](https://github.com/user-attachments/assets/44a4cd34-54cb-41c4-a512-bc54ba07b66e)

All settings EXCEPT for Password are saved between successful executions.  

## Find/Folder
This is the next menu option that you will use.  
This will open a dialog box showing all the email folders that you have in your account.  
Select the one that has the emails that you want to delete, and press OK.  
![image](https://github.com/user-attachments/assets/31364b66-f254-49ea-badf-e84ba52fe8cf)

## Find/Search
This is the next menu option that you will use.
This will open a dialog box that allows you to enter a set of AND related filters.  So every filter you enter must be true for the email to be found.  
This example will search for emails from the 1st of January 2015 to the 31st of December 2019, where the Sender contains the word linkedin and the Subject contains the words add me.  

![image](https://github.com/user-attachments/assets/c3015f98-7559-4649-ae3a-def2620daa15)


## Email List
After you hit OK, the search will be run, and the progress bar will move as each email's date, from, to and subject are added to the list.  
In the example below, you can see that 155 records were found for deletion.  
![image](https://github.com/user-attachments/assets/893107a6-9e2a-42b5-a031-5d6dd2fc0252)

You can remove entries from the list by selecting them (multi select is available) using standard windows mouse movements, and then hitting the delete key on the keyboard.  This does NOT remove emails from the server, just from the list to delete.  
If you compare this and the previous picture, you will see that some of the records have been removed from the list, as only 143 remain.  
![image](https://github.com/user-attachments/assets/8788b7bb-984e-4fb2-af58-2d90c88f229f)

The headings can be clicked on to sort the emails by each heading.  Clicking more than once will change from Ascending to Descending (or vice versa).  
## Delete
The 2nd last menu option that will be used.  

This will delete from the server ALL the emails that are in the list.  It does this in batches of 10 by marking 10 emails to be deleted, and then purging that set of 10 messages.  It then repeats that until all messages in the list are deleted.  
The list is updated as each message is deleted, and the progress bar will show how far through the process is.  

## Cancel
This menu option becomes available as soon as the delete process starts.  Clicking Cancel will stop the delete process.  

