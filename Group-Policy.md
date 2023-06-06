# [What is Group Policy and What Role Does It Play in Data Security](https://www.lepide.com/blog/what-is-group-policy-gpo-and-what-role-does-it-play-in-data-security/)

- What role does Group Policy play in Windows Active Directory?
  - It facilitates a wide variety of advanced settings that network administrators can use to control the working environment of users and 
     computer accounts in Active Directory
- Name and describe different ways GPOs can benefit security.
  - GPOs can be used to determine what a specific user sees when they launch and internet browsers
  - GPOs can be used to configured what network-connected resources is avaiable to a user when they login
  - GPOs can be used to customize security protocols and practices 
  - GPOs can be used to establish password length, complexity and other requirements.
  - GPOs can be used to simplify tasks by applying standardized and universal settings.
  - GPOs can be used to deploy software updates and system patches to ensure your environment is healthy and up to date against the latest 
    security threats.
- How can the acronym “LSDOU” help you figure out which policies are in effect?
  - The local computer policy is the first to be processed, followed by the site level to domain AD policies, then finally into organization 
    units. If there happen to be conflicting policies in LSDOU, the last applied policies win out.
