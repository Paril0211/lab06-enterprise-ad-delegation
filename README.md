Lab 06: Enterprise OU, Group Policy, and Delegated Password Resets

Purpose
Design a department-based Active Directory structure that supports targeted policy and least-privilege help-desk administration.

Environment
Windows Server 2022 Active Directory Domain Services in an Oracle VirtualBox lab, Group Policy Management, Windows PowerShell, ServiceNow, and GitHub.

Directory design
Corp contains Finance, IT, Groups, and Admin Accounts. Finance and IT each contain Users and Computers OUs. Global Security groups represent Finance users, IT users, and the password-reset help-desk role.

Policy control
GPO-Finance-ControlPanel-Restriction is linked only to the Finance Users OU. Group Policy Modeling confirms the intended Winning GPO for fin.user1 without linking the restriction at the domain root.

Delegated administration
Before delegation, hd.tech1 received a terminating permissions error when attempting to reset fin.user1. GG-Helpdesk-PasswordReset was then delegated only the task Reset user passwords and force password change at next logon on the Finance Users OU. The repeated reset succeeded without adding hd.tech1 to Domain Admins.

Validation evidence
The evidence set contains the OU tree, security-group membership, Group Policy Modeling report, expected pre-delegation error, successful post-delegation test, and successful Windows Security event 4724 when success auditing is active.

Rollback
Remove the delegation from the Finance Users OU, unlink GPO-Finance-ControlPanel-Restriction, verify the policy is no longer in scope, then remove the Lab 06 test accounts, groups, and OUs if the lab is no longer needed.

Outcome
This lab demonstrates OU architecture, GPO scoping, least-privilege delegation, controlled validation, auditing, and support documentation without claiming production scale.
