
Used command ssh bandit9@bandit.labs.overthewire.org -p 2220 to logged into level 9
Used password got from level 8-9
Here it said The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters
So I used the command strings data.txt  but got piles of strings even tho I got passwords from it 

<img width="701" height="954" alt="image" src="https://github.com/user-attachments/assets/27fc250c-b1f4-4c30-9b6d-a1b62ff3e153" />


So I used the command strings data.txt | grep “==” so this command  scans through binary data and only will give human readable text and grep filtered only lines contained “ ==” .

<img width="353" height="92" alt="image" src="https://github.com/user-attachments/assets/9a84ad2e-cc24-475c-9ea9-3aff9a33cf44" />
