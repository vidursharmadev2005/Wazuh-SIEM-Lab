# What is Wazuh?
**Wazuh** is an open source SIEM platform that is used to monitor logs, check file integrity, detect suspicious activity using detection rules and generate security alerts.  
The structure of wazuh can be described as below -   
```mermaid
graph TD
A[Wazuh Agent]-->|sends logs|B[Wazuh Manager]-->|analyzes them|C[Wazuh Dashboard]-->|Display information|D[User]  
```
## What is a Wazuh Agent?
To understand it simply consider a Wazuh Agent like a security or surveillance camera which checks for all the logs and then sends them to the Wazuh Manager.  
What is does is -  
- Running Processes 
- Failed login attempts
- File changes
- Authentication logs
- Security logs

## What is a Wazuh Manager?
Think of this as an SOC Analyst's brain it analyzes all the logs and information sent by the Wazuh Agent, it checks the logs, analyzes them and thinks -  
- Is this normal?
- Detects suspicious acitivity using detection rules
- How severe is it?
- Should i create an alert?

