# [What is Active Directory?](https://www.cyberark.com/what-is/active-directory/)

- What exactly is “Active Directory” and are the key services it provides?
  - AD is Microsoft's directory and identity management server for Windows domain networks.
  - Services include:
    - Active Directory Domain Services (AD DS): Used to manage users and resources
    - Active Directory Lightweight Directory Services (AD LDS): used for directory enabled applications
    - Active Directory Certificate Services (AD CS): used for for issuing and managing digital security certificates.
    - Active Directory Federation Services (AD FS): used for sharing identity and access management information across organizations and 
      enterprises.
    - Active Directory Rights Management Services (AD RMS): used for information rights management (controlling access permissions to 
      documents, workbooks, presentations, etc.)

- What are the differences between a domain, forest, and tree in Active Directory?
  - A domain: Identified by a DNS name like (google.com). It is a collection of objects (users, devices etc) that share the same acive 
    directory database.
  - A tree: It is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like mgh.hardard.edu)
  - A forest: Is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of 
    a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

- How can objects (e.g. users, devices) within a domain be grouped?
  - Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators 
    can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs 
    to simplify administration. OUs also make it easier to delegate control over resources to various administrators.

- Explain the benefits of Active Directory, as you would to a family member.
  - Security: Improve security by controlling access to the company stuff (files, images, names etc)
  - Extensibility: An easy way to organize people and their roles in a company
  - Simplicity: Easy for admins to manage who an employee is and what they should be able to access from one location.
  - Resiliency: Making sure there are copies (backups) of the information that the company uses to manage how they function. 