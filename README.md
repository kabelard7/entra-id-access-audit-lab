# Entra ID Access Audit and Remediation Lab

**Status:** In progress. Audit complete, fixes underway.

An access audit of a simulated 9-person company in Microsoft Entra ID. I compared an HR roster with the accounts, groups, and roles in Entra ID and found four access problems across onboarding, transfers, and offboarding.

> **Simulated environment:** All employees are fictional. Accounts were created for this lab, and HR dates are simulated. Tenant details, object IDs, IP addresses, and locations are covered in the screenshots.

## The problem

The company has no formal process for managing access when people join, change jobs, or leave. The goal was to find accounts whose access doesn't match HR records, fix them, and document the evidence.

## Tools

- Microsoft Entra admin center
- Entra ID sign-in logs
- HR roster: [hr-roster.csv](hr-roster.csv)

## How I audited access

1. Used the HR roster as the source of truth.
2. Matched each employee to an Entra ID account by employee ID.
3. Compared department and job title with group memberships and assigned roles.
4. Tested sign-ins to confirm whether access worked.

## Summary of findings

| # | Finding | Employee | Status |
|---|---|---|---|
| 1 | Former employee still has access | Dana Gram | Fix pending |
| 2 | Access kept after changing departments | Marcus Spear | Fix pending |
| 3 | Help desk technician is a Global Administrator | Priya Matthew | Fix pending |
| 4 | New hires have no accounts | Jordan Ellis, Sofia Martin | Fix pending |

The HR roster:

![HR roster with employee IDs, job titles, and status](screenshots/before/10-hr-roster.png)

The groups in scope:

![Four department security groups](screenshots/before/12-all-groups.png)

## Finding 1: Former employee still has access

HR lists Dana as terminated on November 12, 2026. Her account was still enabled, licensed, and in the Marketing group. A successful sign-in on December 23, 2026 confirmed the access still worked. The sign-in log is the evidence for this; the account overview screenshot does not show the sign-in.

**Risk:** Orphaned Account. Dana could sabotage the company and/or download sensetive data

![Dana's account is enabled with one license](screenshots/before/02-dana-account-enabled.png)
![Dana is still in the Marketing group](screenshots/before/01-dana-marketing-group.png)
![Successful sign-in after Dana's end date](screenshots/before/11-dana-sign-in-log.png)

## Finding 2: Access kept after changing departments

Marcus moved from Sales to HR. He was added to the HR group but never removed from the Sales group.

**Risk:** Privilege Creep. Marcus has unnecessary access he only needs the access to do his current job ( Least Privilege.) 

![Marcus is in both the HR and Sales groups](screenshots/before/05-marcus-both-groups.png)
![HR group members](screenshots/before/03-marcus-hr-group.png)
![Sales group members](screenshots/before/04-marcus-sales-group.png)

## Finding 3: Help desk technician is a Global Administrator

Priya's job is to reset passwords for regular staff, but her account had Global Administrator, which can manage all of Entra ID.

**Risk:** Excessive Privilege. Priya can change user roles and permission.

![Priya has the Global Administrator role](screenshots/before/06-priya-global-admin.png)

## Finding 4: New hires have no accounts

HR shows Jordan (RI513777) and Sofia (RI314718) started on December 22, 2026. Neither appeared in the Entra ID user list, and sign-in attempts with their usernames failed.

**Risk:** Both new Hires will not be able to productive first day of work 

![User list without Jordan or Sofia](screenshots/before/07-all-users.png)
![Failed sign-in for Jordan](screenshots/before/08-jordan-no-account.png)
![Failed sign-in for Sofia](screenshots/before/09-sofia-no-account.png)

## Fixes and proof

In progress. This section will show each fix, how it was tested, and the matching audit log entries.
