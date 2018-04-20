Welcome to the CalBackup wiki!

CalBackup is written to use EWS to connect to a mailbox in order to create a backup copy of the Calendar. 

You can use the tool to connect directly to a mailbox (don't use any command switches), or you can use the -M switch with the SMTP address that the tool will connect to. It does this using Exchange Impersonation. To see how to set this up please check out the following:

How to: Configure impersonation:
https://msdn.microsoft.com/en-us/library/office/dn722376(v=exchg.150).aspx

It will also restore when using the -R command line switch, but will restore to the CalRestore folder, which the tool creates under the Calendar folder. Items can be copied back to the Calendar as needed from there. Please note that if you have items in both the Calendar and in the CalRestore folder, then you might end up with two Reminders for your meetings - since the meeting is located in both folders.

`=========`  
`CalBackup`  
`=========`  
`Backs up Calendar Items to the CalBackup subfolder under the Recoverable Items folder.`  

`Usage:`  
`CalBackup [-M <SMTP Address>] [-R] [-?]`  

`-M   [Mailbox - will connect to the mailbox and perform the backup.]`     
`-R   [Restores items from the CalBackup folder to the CalRestore folder.]`  
`-?   [Shows this usage information.]`  
