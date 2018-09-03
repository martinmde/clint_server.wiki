The server can connect to maximally 20 clients.

The server stores data as individual files.
Every project gets its own project directory. 
Version control is done using git.

The client can access data based on user rights
and  file locking status  to allow multi-user 
collaboration.

The server directory looks like this (containing 6 projects):

[projects.txt](https://github.com/martinmde/clint_server/wiki/projects.txt) (  accessible by all users)\
[users_roles_projects.txt](https://github.com/martinmde/clint_server/wiki/users_roles_projects.txt) (  accessible by all users )\
[passwords.txt](https://github.com/martinmde/clint_server/wiki/passwords.txt) (  accessible only by server )\
bml_050\
bma450\
bma400\
bmi380\
bma42x\
bmi263

The root directory for the server is \
c:\\client_server\\ \
where projects.txt, users.txt and passwords.txt are stored as well as the project directories