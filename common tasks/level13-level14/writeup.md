Used command ssh bandit13@bandit.labs.overthewire.org -p 2220 to logged into level 13 Used password got from level 12-13.
unlike normal task here the password was not given but a private key.
i used the ls command to get the hint that the " sshkey.private".
then i exit from then level 13 with exit command.
used the command ssh -i sshkey.private bandit14@localhost -p 2220 ..
which logged me into bandit14
then used cat and path of bandit14 .
got the password.


<img width="308" height="307" alt="image" src="https://github.com/user-attachments/assets/0890935c-c983-42d8-8e54-2528c5caab6e" />


<img width="308" height="223" alt="image" src="https://github.com/user-attachments/assets/96cc52fb-11ee-4358-8488-5290b7f8e0fd" />
