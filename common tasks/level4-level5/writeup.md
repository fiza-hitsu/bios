
Used command ssh bandit4@bandit.labs.overthewire.org -p 2220 to logged into level 4
Used password got from level 3-4
Ran command cd inhere to get into the directrory  inhere
Ran ls command and find many files 
Only one file contain password as it in human readable form 
Ran command file ./* to get everything in this folder 
And found file07 as ASCII text which means its human readable form 
Ran command cat ./-file07 to get the password
Again use ./ as without this due to the – before the file name the linux will think it as a command 
<img width="554" height="301" alt="image" src="https://github.com/user-attachments/assets/12c3c124-cf1a-4d3b-821a-3e7a206b1592" />
