# CIA: Confidentiality, Integrity & Availability
- Confidentiality:
  - To prevent dislosure of data to unauthorized entities
  - Requires sensitivy level to be determined before puttin any access controls in place
  - Identification, authentication, authorization & encryption can be used to maintain data confidentiality

- Integrity
  - Ensure data is protected from unauthorized modification or corruption
  - The goal is to preserve the consistency of data, including data stored in files, databases, systems and networks.

- Availability
  - Ensure that data is accessible when and here it is needed.
  - Availability is impacted when:
    - Attacks are carried out that disable to criple a system
    - Service loss occurs during and after disasters

# Threats
- Internal
  - Sourced within a network; inside a firewall
  - Have already discovered and penetrated the network which is 2/3 of the hacking process.

- External
  - Comes from outside the firewall
  - Depending on the hacker’s ability level, a different approach is required when pen testing for vulnerabilities

# Vulnerabilities
- Common Vulnerabilities and Exposures (CVE)
  - System of ranking vulnerabilities discovered based on predefined metrics
  - The output of the classification system is a database called CVE
  - CVE is maintained by MITRE corp where each vulnerability has a letter/number identifier, description, environment for success and proper 
     mitigation.
  
- Zero Day
  - Antivirus  software used definition files to identify known malware
  - The files must be updated frequently (this can be automated)
  - Unidentified virus needs to have a defination files that can be downloaded in order for the software to protect against the virus
  - Zero-day attacks is the condition assigned to the first day a new virus is released and therefore no known fixes exist.
  - Zero day also applies to operating system bug that has not been corrected. 

- Exploits
  - Occurs when a threat agent takes advantage os a vulnerability and uses it to advance an attack.
  - Most vulnerabilities can be identified and mitigated by using a network attack to take advantage of a vulnerability

# Least Privilege
- This is based on the concept that a user should only be given access to only the resources they need to perform their job.

# Role-Based Access
- Prescribes creating roles or sets of permission required for various jobs and assigning those permissions to security groups.
- When a new employee is created, they are sompley placed in the security group and thus inherit all the required permissions

# Zero Trust
- Prescribes that when a resource is created, the default permission should be no access. 
- When configuring ACLs on routers, all traffic should be blocked by default and only specific traffic allowed. 

# Defense in Depth
- The practice of using multiple layers of security between data/resources residence and possible attackers
- Strategy options:
  ## Network Segmentation and Enforcement:
    - Segmenenting the network in order to be able to control access from one segment to another.
    - Segmentation can be done over several layers of the OSI model. 
  ## Screened Subnet (Demilitarized Zone)
    - Created with two firewalls and a perimiter between them
    - Traffic must be inspected at each firewall in order to enter the internal network. 
  ## Separation of Duties
    - This concept specifies that any operation that is susceptible to fraud or abuse by employees should be broken into two tasks.
    - These two tasks should then be assinged to different individuals
  ## Network Access Control (NAC)
    - A method of securing network hosts before they are allowed access to the network.
    - Based on a device security settings, system updates and antimalware updates are completed before allowing access.
    - Key components of NAC:
      - Posture Assessment
        - Devices are examined closely where the following items can be checked:
          - Antimalware updates
          - OS updates
          - Windows Registry settings
       - When the assessment is complete and is positive, admission is granted.
       - If issued are found, permision may be denied and the user notified that action must be taken. The device can also be directed to a 
        remidiation server that can install missing updates or quarantice the device if necessary. 
     - Guest Network
       - A device using a form of NAC is first placed in a guest network until posture assessment id completed
       - Guest network will not allow access to the balance of the network to prevent the devise from introducing issues to the network. 
     - Persistent vc Nonpersistent Agents
       - Persistent agent 
         - is intalled on a NAC client and starts when the OS loads. 
         - Provides functionality that is not present in a nonpersistent agent suc as system-wide notifications/alerts and auto/manual 
           remediation
       - Nonpersistent agent 
        - is used to access the device only during the onetime check-in at login. Usually this is through a captive portal.
        - is removed when the authenitcation web page is closed
        - is used to support the assessment of endpoints not owned by the organization 
  ## Honeypot
    - Systems configured to be attractive to hackers to lure them into spending enough time attacking them while information is gathered abou 
      the attack. 
    - These systems should have no direct connection to valuable systems. They only serve to divert attention from valuable resources in order 
       to gather as much information about the attack as possible. 

# Authenticaton Methods
- Multifactor
  - Adding one more layer of security to the authenticaton process by verifying 1+ characteristics of a user before allowing access. 
  - Users can be identified by: 
    - Something they know (password)
    - Something they are (biometrics)
    - Something they possess (smart card, cellphone)
    - Somewhere they are (location)
    - Something they do (behaviour)
  - Possession or one identifier will not be sufficient to gain access
  - The trade-off to the increased security is and inconvinient authentication process for the user and/or the high cost of biometric 
    authentication services 
- Authentication, Authorization, Accounting (AAA)
  - They are systemized, conceptual models for managing network security. The tow common implementation are:
    - RADIUS: Remote Authentication Dial-In User Service
      - It is an authentication and accounting service
      - Verifies used over various types of links indluding dial-up
      - RADIUS server is using to store username/passwords of their clients ina central spot as such connections are configured to pass 
        authentication requests. 
      - RADIUS servers are client-server based authentication and encryption services maintain user profiles in central database.
      - RADIUS is also used in firewalls. A user must provide login info to access a certain TCP/IP port. The firewall contacts RADIUS server 
        to verify the credentials. If successful, the user is granted access to that port. 
    - TACACS+: Terminal Access Controller Access Control System Plus  
      - It separates the authentication and authorization profiles into two. 
      - It utilizes connection-based TCP
  
