
Used command ssh bandit6@bandit.labs.overthewire.org -p 2220 to logged into level 6
Used password got from level 5-6
It said “ The password for the next level is stored somewhere on the server and has all of the following properties:
•	owned by user bandit7
•	owned by group bandit6
•	33 bytes in size”
So I ran the command find / -user bandit7 -group bandit6 -size 33c
I got plenty of files and all things in linux I searched for a while got a file said password 
I ran the command cat including the path of the password file to get the password.
