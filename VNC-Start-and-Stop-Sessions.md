The following assumes you have [VNC View](https://www.realvnc.com/en/connect/download/viewer/) already installed 

## TO STOP SESSION 
In terminal on your computer: 
ssh apongos@kerfuffle.mit.edu 

Password: 

To see the sessions:      
>>ls -a ~/.vnc/*.pid 

Now you can see your current mindhive sessions 
To Kill them, get the session ## and the commenad is: 

>>vncserver -kill :## 

To see the sessions: ls -a ~/.vnc/*.pid 
This should now return an error if you properly killed sessions
 

## TO START SESSION 
In terminal on your computer: 
ssh hopekean@kerfuffle.mit.edu 
password

>>vncserver -geometry 1440x900 

        

vncserver —geometry 1440x900 

You should now see "New Desktop is kerfuffle:<##>" 

In the VNC viewer app, type the following in the url bar:
>>kerfuffle.mit.edu:<##> ---the <##> is the number from above

(new vnc sesh id) 

VNC Viewer 
kerfuffle.mit.edu:4 
kerfuffle.mit.edu:4 

The session should now be running
 

 

