WIRESHARK
STEP-1
*Wireshark is a pre-installed tool in kali linux. Open the wireshark, ckeck the intrenet connectivity and select the interface.  

![image](https://github.com/user-attachments/assets/e22636a5-f272-4960-8dde-b3e39ac8b4eb)

STEP-2
*In browser, test with a website. We have used testfire.net website, then opened the login page.
 
STEP-2
*In browser, test with a website. We have used testfire.net website, then opened the login page.
 
![image](https://github.com/user-attachments/assets/45c16a04-8ce7-43ae-bf0f-540cfc91cf6a)


STEP-3
* Try to login, we may not be able to but we can capture the username and password with the help of wireshark.
 
![image](https://github.com/user-attachments/assets/6e11e7fd-da12-42d0-8226-a391f2a6134f)


STEP-4
*Now switch to wireshark, use the command http.request.method==”POST”.

![image](https://github.com/user-attachments/assets/ce2a577d-7d30-4157-87d9-1332a5f7b951)

 
STEP-5
*Captured hhtp packets will be displayed and in that we need to find httpp packets we used for that website.
 
![image](https://github.com/user-attachments/assets/1c1f0cd0-cde3-4fb0-8195-70a8f3d28429)


STEP-6
*If we click the packet of the websites, user name and password will be displayed.
 
![image](https://github.com/user-attachments/assets/c13fb145-53a3-4a5f-9681-13ea370945c1)


