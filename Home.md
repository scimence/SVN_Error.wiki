Welcome to the SVN_Error wiki!

# 1、Error: Commit failed. Please execute the 'Cleanup' command.

Commit
Commit failed (details follow):
Working copy 'E:\GitHub\ChannelDemo' locked.
'E:\GitHub\ChannelDemo' is already locked.
Please execute the 'Cleanup' command.

![.svn/wc.db has been locked](https://raw.githubusercontent.com/scimence/SVN_Error/master/Commit failed.png)


## Solution: Use DataBase Tool "[DB.Browser.for.SQLite-3.10.1-win64.exe](https://raw.githubusercontent.com/scimence/SVN_Error/master/files/DB.Browser.for.SQLite-3.10.1-win64.exe)" to solve it
![use DB tool open the wc.db](https://raw.githubusercontent.com/scimence/SVN_Error/master/pics/WC_LOCK.png)

![WC_LOCK table delete this iteam](https://raw.githubusercontent.com/scimence/SVN_Error/master/pics/WC_LOCK2.png)

![no errors now](https://raw.githubusercontent.com/scimence/SVN_Error/master/pics/WC_LOCK3.png)


# 2、Error: Previous operation has not finished; 
run 'cleanup' if it was interrupted

## Solution: Use [https://raw.githubusercontent.com/scimence/SVN_Error/master/files/sqlite3.zip](unzip and put it to you project) to fix it
![put it to you project dir .svn](https://raw.githubusercontent.com/scimence/SVN_Error/master/pics/repair2.png)

input the command to Clean up
![input "delet form work_queue;"](https://raw.githubusercontent.com/scimence/SVN_Error/master/pics/Commit failed clean up.png)




