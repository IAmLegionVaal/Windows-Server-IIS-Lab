# Windows Server IIS Lab

![Status](https://img.shields.io/badge/Project-Completed-success)
![Windows Server](https://img.shields.io/badge/Platform-Windows%20Server-0078D4)
![IIS](https://img.shields.io/badge/Service-IIS-2F6FED)

A completed Windows Server lab in which I installed Internet Information Services, hosted an internal website, configured DNS and bindings, enabled HTTPS and validated access from domain clients.

> **Status:** Completed and validated. This repository documents work already performed in a private lab. Real domain names, hostnames, certificates, addresses and site content have been generalized.

## Objectives completed

- Installed IIS and the required management components
- Created and hosted an internal website
- Configured the website content path and NTFS permissions
- Added a DNS record for the internal site
- Configured hostname bindings
- Created and applied an HTTPS certificate
- Tested HTTP and HTTPS access from domain clients
- Reviewed IIS access and error logs
- Documented troubleshooting findings

## Implementation summary

1. Installed the Web Server role and IIS management tools.
2. Created a dedicated folder for the website content.
3. Assigned the required filesystem permissions to the IIS identity.
4. Created the site and configured its physical path.
5. Added HTTP and hostname bindings.
6. Added an internal DNS record for the site name.
7. Created or selected a certificate and configured an HTTPS binding.
8. Tested the website from both the server and domain-joined clients.
9. Reviewed IIS logs and corrected binding, permission and name-resolution issues.

## Validation commands

```powershell
Get-WindowsFeature Web-Server
Get-Website
Get-WebBinding
Get-WebAppPoolState
Test-NetConnection <server-name> -Port 80
Test-NetConnection <server-name> -Port 443
```

```cmd
iisreset /status
```

## Outcome

The internal website was successfully hosted through IIS and reached by name from the domain clients. HTTP and HTTPS bindings worked as configured, and IIS logging provided evidence of client requests and troubleshooting information.

## Findings

- A running IIS service did not guarantee that the site was reachable; DNS, bindings, firewall rules, application-pool state and NTFS permissions all affected access.
- Hostname bindings allowed multiple sites to share one server address but required matching DNS records and request host headers.
- HTTPS protected transport but also introduced certificate-name and trust requirements that had to match the site configuration.
- IIS logs were more useful than browser error messages when identifying whether a request reached the server.
- Granting broad filesystem permissions solved access errors quickly but weakened security; assigning only the required IIS identity permissions was the better approach.
- Testing locally and from a remote client helped separate server configuration problems from network or DNS problems.

## Skills demonstrated

- Windows Server role installation
- IIS website administration
- DNS and hostname bindings
- NTFS permissions for web content
- HTTPS certificate binding
- Windows Firewall validation
- IIS log analysis
- Technical documentation

## Security notes

- No real certificate private key or internal site data is included.
- All environment-specific values are generalized.
- The lab was completed in a controlled non-production environment.

## Author

**Dewald Pretorius** — L2 IT Support Engineer
