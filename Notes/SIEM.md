# What is SIEM?
SIEM stands for **Security information and Event Management**, this is a combined form of Security Information Management ( SIM ) and Security Event Management ( SEM ), let us understand what an SIEM does with a simple analogy -  
A computer system recieves almost a million logs everyday, **logs** are raw data, for eg :  
- Failed login
- File deleted 
- File created 
- Successful login
- Application installed, etc  

It'll be very hard to analyze this data in every system, that is where an SIEM comes in handy, all the raw data from every device comes to the SIEM and the SIEM collects and stores the data. Then it analyze the data and generate events if there is any suspicious activity detected. 


## Logs V/S Events :
Now let us understand what are logs and events?  
**Logs** - As we understood logs are just raw data and are collected by the SIEM for analysis, logs comes all the time 24/7 into the SIEM from systems, the main work is to detect any suspicious acitivity and generate an alert if a repeated pattern of logs is followed.  

**Events** - When there is a repeated pattern of logs followed then the SIEM generates an event that is basically a sum of a repeated pattern of logs and an alert is created.  
for eg : **10 Failed login attempts from device A**  

## Why organizations use SIEM?
Organizations use SIEM for the following purposes -  
- Collecting logs
- Store them carefully
- Analyze different logs
- Check for any suspicious acitvity 
- Generate an alert
- Help analysts investigate different incidents