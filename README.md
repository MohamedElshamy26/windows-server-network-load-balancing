# Windows Server: Domain Configuration and Network Load Balancing

My graduation project in Windows Server: a domain setup where the servers answer as one, so the service keeps running if one of them goes down.

## What the setup does
- Windows Server is configured as a domain: Active Directory Domain Services, with DNS and DHCP.
- User accounts, permissions and Group Policy are managed from the domain, so what a user can reach follows their role.
- Two or more servers are joined into one Network Load Balancing (NLB) cluster, so they answer as a single server and requests are spread across them instead of all landing on one.
- If one server stops, the others keep serving, so the service does not stop.

## What I did
- Installed and configured Windows Server for the project.
- Set up the domain: Active Directory Domain Services, DNS and DHCP.
- Created user accounts and set permissions and Group Policy.
- Set up the Network Load Balancing cluster and joined the servers to it.

## Notes
Project files and screenshots are not here yet.
