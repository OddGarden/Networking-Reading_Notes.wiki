# [What is a Windows Domain and How Does It Affect My PC?](https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/)

- Explain the role of a Domain Controller?
  - A large number of PCs on a network can be managed from one central point. The PCs are part of a domain. Each domain has one or more 
    servers that manage the domain and the PCs on the domain. These servers are known as domain controllers.
  - User accounts and passwords are authenticated using domain controllers
  - Group policy setting can be set on the domain controller. All PCs will inherit these settings.
- What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security 
  risks?
- Describe how group policies are used in domains?
  - A GPO is a collection of settings and configurations that can be applied to user accounts and computer objects within an Active Directory 
   (AD) domain.
  - Administrators can define policies once and have them automatically applied to multiple users and computers in the domain.
  - Group policies follow a hierarchy where policies at different levels can be applied. 
  - Group policies cover a wide range of settings and configurations. They can enforce security policies, define system configurations, manage 
    user preferences, deploy software, control access to resources, and more. 
  - Administrators utilize the Group Policy Management Console (GPMC) to create, manage, and link GPOs.
  - Group policies are automatically applied to user accounts and computer objects in the domain when they log in or start up. 
  - Group policies enforce the defined settings and configurations. They ensure consistency and standardization across the domain by 
    preventing users from modifying specific settings or configurations on their own machines.
  - Group Policy Preferences (GPP) allow administrators to configure user and computer settings that users can modify. 
- In what other ways can you think of that domains could be used beyond what was presented in the reading?