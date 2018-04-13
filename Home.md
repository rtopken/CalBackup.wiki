Welcome to the CalBackup wiki!

CalBackup is written to use EWS to connect to a mailbox in order to create a backup copy of the Calendar. 

You can use the tool to connect directly to a mailbox (don't use any command switches), or you can use the -M switch with the SMTP address that the tool will connect to. It does this using Exchange Impersonation. To see how to set this up please check out the following:

How to: Configure impersonation:
https://msdn.microsoft.com/en-us/library/office/dn722376(v=exchg.150).aspx

`=========`  
`CalBackup`  
`=========`  
`Backs up Calendar Items to the CalBackup subfolder under the Calendar folder.`  

`Usage:`  
`CalBackup [-M <SMTP Address>] [-H] [-R] [-?]`  

`-M   [Mailbox - will connect to the mailbox and perform the backup.]`  
`-H   [Create and use a Hidden CalBackup subfolder under the Calendar folder.]`   
`-R   [Restores items from the CalBackup folder back to the Calendar folder.]`  
`-?   [Shows this usage information.]`  

`With the -M switch you will want to use the smtp address of the mailbox you wish to do the backup for.`  
