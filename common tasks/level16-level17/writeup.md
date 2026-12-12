Used command ssh bandit16@bandit.labs.overthewire.org -p 2220 to logged into level 16
Used password got from level 15-16.
used the command nmap -p 31000-32000 localhost.
nmap -p helps to find out which port btw 31000 and 32000 is active .
after using this command i got 5 active port. 
i seperatly tried each port with openssl s_client localhost: port.
and the port 31790 worked .
i pasted the password of bandit16.
and got a big chunk of text.
i copied that text and saved it into the kali afted exit the banditserver . using nano as bandit017.key.
then i actived the permission using chmod 600 .
then ran the ssh command . 
it directly logged me into the bandit17.
to get the pass i ran cat /etc/bandit_pass/bandit17 and saved the password in my passwords folder.

<img width="336" height="159" alt="image" src="https://github.com/user-attachments/assets/be3ff53f-ec6c-467f-8ec2-77b88e414399" />

<img width="244" height="387" alt="image" src="https://github.com/user-attachments/assets/60169db4-4caa-4568-a264-a90b305b49b2" />

<img width="257" height="47" alt="image" src="https://github.com/user-attachments/assets/49a2877d-3b3c-4a71-bb68-6a5363c31bc7" />
