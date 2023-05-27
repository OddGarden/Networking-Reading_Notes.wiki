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
- Single Sign-On (SSO)
  - A user logs into the domain, the domain controller issues them an access token.
  - The access token contains a list of all the resources a user has access to. 
  - Everytime a user accesses a resource, the token is verified behind the scenes.
- LDAP: Lightweight Directory Access Protocol
  - A database designed to centralize data management regarding network subjects and objects. 
  - Contains a hierachy that includes users, groups, systems, servers, client workstations etc
  - Used by many applications that require access tot hat information. 
- Kerberos
  - A security system that establishes a user's identity when they first logon to a system that running Kerberos. 
  - Upon sucessful login, Kerberos will issue a ticket that will auto refresh as long as a user is logged in. 
  - The ticket refresh process means all systems in a Kerberos domain must have synchoronized clocks. 
- Local Authenticaton
  - A user's location username/password are verified with the local user database called Security Accounts Manager (SAM)
- 802.1x
  - A framework for centralized port-based authentication. 
  - It can be applied to both wireless and wired networks
  - It uses three components:
    - supplicant: user (or device) requesting access
    - authenticator: device through which supplicatnt is attempting to access the network
      - This can be a variety of network access devices: remote servers, switches, wireless access points
    - authentication server: the centralized device that performs the authentication
      - This can be performed by RADIUS or TACACS+
  - Authenticator requests credentials from supplicant. Authenticator relays credentials to authenticaion server. Authentication server will 
    respond to authenticator. If successfully verified, authenticator will open port for the supplicant to access the network.
- Extensible Authentication Protocal (EAP)
  - Framework that enhances 802.1x framework
  - desribes a basic set of actions that will take place 
- Protected Extensible Authentication Protocol (PEAP)
  - Encapsulates EAP within an encrypted transport layer security (TLS) tunnel.
  - Requires only a server side PKI certificate to create a secure TLS tunnel to protect user authentication
- EAP-FAST
  - Works in two stages:
    - stage 1: TLS tunnel is established using a pre-shared key called Protected Authentication Credential (PAC)
    - stage 2: A series of TLV (type/length/value) encoded data is used to carry a user authentication
- EAP-TLS
  - Is the most secure method but also the most difficult to configure and maintain
  - A certicate must be installed on the authentication server and the client. 
  - A pair of keys on the authentication server and the client each need to be generated, signed using a PKI and installed on the devices.
    - On the station side, the keys can be issued for the machine itself and/or the user. 
  - To successfully authentication , the station and authentication server exhange certificates and identify each other. 
  - After authentication is complete and successful, random session keys are created for encryption
- Preshare key
  - Is the most labor intensive
  - requires all devices share the same key and the AP 
  - the keys need to be be changed frequently in order to provide adequate security

# Security Risk Assessments
- Threat Assessment
  - Performed prior to a vulnerability or pentest
  - Identifies that types of risks that are of concern
  - Identification is enhanced by using threat feeds
  - The feeds provide alerts as quickly as possible about new threats that have occured. 
  - The feeds contain: suspicious domains, lists of known malware hashes, IP addresses associated with maliciuos activity
- Vulnerability Assessment
  - A vulnerability scan will probe for security weakness
  - A security polidy will address they they and frquency of vulnerability scans
- Penetration Testing
  - Designed to simulate an attack on a system, network or application
  - It attempts to exploit vulnerabilities rather than just identify them
  - Strategies for pentesting:
    - Blind test: Testing team is provided with limited knowledge of the network systems and devices and relies on publicly available info. 
      Security team is aware of an incoming attack. 
    - Double-Blind test: Testing team using limited knowlege on the network and security team is unaware of an incoming attack. 
    - Target Test: Both the testing team and the security team are provided maximum knowledge of the network systems and the type of test that 
      will occur. 

# Business Risk Assessments
- Process Assessment
  - is an examination of all processes, policies and procedures that govern the way we do things
  - the goal is continuos improvement
- Vendor Assessment
  - A careful review of all vendor relationships asking the following questions:
    - Are SLAs as roubust as they should be and do they focus on security requirements?
    - Are we too reliant on a single vendor for critical supplies and services? if ther a single point of failure in the supply chain?
    - Does the access required indicate the need for additional agreements such as inter-connection agreement?

# Security Information and Event Management (SIEM)
- a term for software products and services combining security information management (SIM) and security event management (SEM).
- provides are real time analysis of security alerts generated by network hardware and applications
- provides log security data and can generate reports for compliance purposes
- generate alerts or notifications when an issue is discovered.
