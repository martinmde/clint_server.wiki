The users_roles_projects.txt file contains all user names, their role and their project
Since users can be assigned to different projects their names can appear
multiple times.
Only the server can modify this file.

Roles are :  

1.  **server_admin**
1.  **project_admin**
1.  **editor**
1.  **reader**


***

1. server_admin has full access rights 
1. project_admin  can modify (add) users assigned to his project
1. editor can do edits  within his project  
1. reader  can only read his project contents

A users.txt  file looks like that:

**mac1rt server_admin  (none)**\
**fle7rt project_admin  bmi380**\
**fle7rt editor  bmi380**\
**fle7rt editor bmi263**\
**mac1rt editor  bmi380**\
**ffischer reader bmi380**\
**mac1rt project_admin bmi263**\
**(none) (none) (none)**


"(none) (none) (none)"  tells the file reader\
to not read beyond this line.\
Every line has 3 string entries.




    