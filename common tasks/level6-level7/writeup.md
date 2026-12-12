
Used command ssh bandit6@bandit.labs.overthewire.org -p 2220 to logged into level 6
Used password got from level 5-6
It said “ The password for the next level is stored somewhere on the server and has all of the following properties:
•	owned by user bandit7
•	owned by group bandit6
•	33 bytes in size”
So I ran the command find / -user bandit7 -group bandit6 -size 33c
I got plenty of files and all things in linux I searched for a while got a file said password 
I ran the command cat including the path of the password file to get the password.
<img width="528" height="910" alt="image" src="https://github.com/user-attachments/assets/6b3db9fe-d60f-4028-925f-6ce507b52e0f" />
<img width="551" height="892" alt="image" src="https://github.com/user-attachments/assets/f0d16d42-da93-4ac8-804c-103b6a6b5b43" />
After running this I find out from net that I can use a simple command just to add  2>/dev/null
By running this I got the password file path  directly.
<img width="700" height="35" alt="image" src="https://github.com/user-attachments/assets/7aadefb6-1733-4c9d-9018-623911ed47bf" />
