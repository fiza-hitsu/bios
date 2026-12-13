The domain task i chose is red teaming task.
First i tried to understand the basics of the 1st task mentioned there.
The outlook of what i understood are:
For this the first thing i need to know bout is LAMP : Linux,Apache,MySQL,PHP.
     Linux: its an operating system where web servers and all run mostly (foundation).
     Apache: its the webserver or messenger, its a software on a server which take the requests , find and sends it back to the screen.
     MySQL: its a database, like a spreadsheet stored on a server that holds all user accounts and details permanantly, like when someone             signed up on a website the details of the user goes to MySQL.
     PHP:  the programming language, the code that do the thinking stuffs, like it checks if the password is correct, save user                      in MySQL, decides what page to show and all.
Next i understood how registration and login actually works:
     HTML FORMS: its a box type thing on registration and login pages where to type login details.
     POST: when click submit the browser sent the details to PHP file using POST.
           As POST hides passwords it doesnt show up to URL bar.
     Password Hashing: before PHP saves passwords into MySQL its encrypt it .its called hashing.
                       so when someone relogin it compares previous hash value with re typed passwords 
                       hash value.
    Cookies: Its make the server remembers you. when u login the server give browser a 
             ID number called cookie. so the browser automatically show this ID everytime 
             u a new page in the site.
    Session: On the server PHP keeps a private file linked to the same ID.
    Logout:  when someone clicked logout PHP delete the saved session.
    
Authentication and Authorization.
    Authentication: it's just who you are, its a login step providing ur identity with a username and password.
    Authorization:  it's what u are allowed to do. once a site done with ur authorization. it check ur role.
                    a normal user can only view and edit their own data.
                    admin can see all user can can delete them too.
File upload.
    database like MySQL are good at storing text and numbers but not photos.
    so when u upload a photo php moves the image into a folder on the server.
    then save path of the file as plaintext in MySQL database .
    when ur profile loads HTML uses that text path to display the picture.
    
    
