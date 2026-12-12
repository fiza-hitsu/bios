
Used command ssh bandit12@bandit.labs.overthewire.org -p 2220 to logged into level 7 Used password got from level 11-12.
made a directory using command mktemp -d as mentioned in the task, because in the home folder i cant write or do anychanges so made a temporary directory.
used the command cd along with  copied the path i got from the above command .
used the command cp to copy the data from the home folder to my temp folder .
used the command xxd -r to change the hexa to binary.
ran the command ls to see the a file data .
ran command file data to find out the file type and it was gzip.
used the command mv data data.gz cuz if i need to decompress a gzip file it should ends with .gz
then used the command gzip -d data.gz as it will decompress the file and left the file as data .
then used file data again to find then file type as bzip2.
then ran the command mv data data.bz2 same way did with gzip file.
then bzip2 -d data.bz2.
then used the command file data to again find out the file is gzip again.
then repeated the steps used for gzip again.
then used the file data to find out the file is POSIX tar type.
ran command tar -xf data to extract and open the tar file.
then ran ls to find out data5.bin file.
again find out the data5.bin is also tar so again run the tar -xf command with data6.bin.
then data6.bin was bzip2 so again did the same steps did for bzip2 earlier. 
then got data6 it was tar again repeated tar step and got data8.bin .
ran file data8.bin it was gzip type so decompressed it using commands.
then got data8 and ran file data8 it was ASCII text so readable form .
used cat data8 and finally GOT THE PASSSWORDD. 


<img width="475" height="125" alt="image" src="https://github.com/user-attachments/assets/f8973250-9f50-49c7-99d4-14984be531b9" />

<img width="476" height="165" alt="image" src="https://github.com/user-attachments/assets/fd843a7b-2f45-4c28-8874-e7d22cf7cf4a" />

<img width="392" height="97" alt="image" src="https://github.com/user-attachments/assets/470536a7-088c-4126-850b-8ee01af7017b" />

<img width="476" height="156" alt="image" src="https://github.com/user-attachments/assets/e7fdd2eb-c575-4fe4-b7dc-59458f49f79a" />
