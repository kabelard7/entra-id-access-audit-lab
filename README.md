# Entra ID Access Audit and Remediation Lab

**Status:** Complete. All four findings fixed and verified.

An access audit of a simulated 9-person company in Microsoft Entra ID. I compared an HR roster with the accounts, groups, and roles in Entra ID and found and fixed four access problems across onboarding, transfers, and offboarding.

> **Simulated environment:** All employees are fictional. Accounts were created for this lab, and HR dates are simulated. Tenant details, object IDs, IP addresses, and locations are covered in the screenshots.

## The problem

The company has no formal process for managing access when people join, change jobs, or leave. The goal was to find accounts whose access doesn't match HR records, fix them, and document the evidence.

## Tools

- Microsoft Entra admin center
- Microsoft 365 admin center
- Entra ID sign-in and audit logs
- HR roster: [hr-roster.csv](hr-roster.csv)

## How I audited access

1. Used the HR roster as the source of truth.
2. Matched each employee to an Entra ID account by employee ID.
3. Compared department and job title with group memberships and assigned roles.
4. Tested sign-ins to confirm whether access worked.

## Summary of findings

| # | Finding | Employee | Status |
|---|---|---|---|
| 1 | Former employee still has access | Dana Gram | Fixed |
| 2 | Access kept after changing departments | Marcus Spear | Fixed |
| 3 | Help desk technician is a Global Administrator | Priya Matthew | Fixed |
| 4 | New hires have no accounts | Jordan Ellis, Sofia Martin | Fixed |

The HR roster:

![HR roster with employee IDs, job titles, and status](screenshots/before/10-hr-roster.png)

The groups in scope:

![Four department security groups](screenshots/before/12-all-groups.png)

## Finding 1: Former employee still has access

HR lists Dana as terminated on November 12, 2026. Her account was still enabled, licensed, and in the Marketing group. A successful sign-in on December 23, 2026 confirmed the access still worked. The sign-in log is the evidence for this; the account overview screenshot does not show the sign-in.

**Risk:** Orphaned account. Dana, or anyone with her password, could still sign in and download or damage sensitive company data after leaving.

![Dana's account is enabled with one license](screenshots/before/02-dana-account-enabled.png)
![Dana is still in the Marketing group](screenshots/before/01-dana-marketing-group.png)
![Successful sign-in after Dana's end date](screenshots/before/11-dana-sign-in-log.png)

**Fix:** Disabled the account, revoked active sessions, removed Dana's Marketing group membership and license, then deleted the account. It can be restored for 30 days.

**Proof:** Sign-in and password reset attempts were both blocked. The sign-in log shows error 50057 (account disabled). The audit log records each access change, and Deleted users shows the account was removed.

![Dana's account is disabled with no groups, roles, or licenses](screenshots/after/13-dana-access-removed.png)
![Dana's sign-in is blocked](screenshots/after/14-dana-sign-in-blocked.png)
![Dana's password reset is blocked](screenshots/after/15-dana-password-reset-blocked.png)
![Sign-in log showing error 50057](screenshots/after/16-dana-blocked-sign-in-log.png)
![Audit log showing the disabled account, revoked sessions, group removal, and license change](screenshots/after/17-dana-full-audit-log.png)
![Dana's account in Deleted users](screenshots/after/18-dana-deleted.png)

## Finding 2: Access kept after changing departments

Marcus moved from Sales to HR. He was added to the HR group but never removed from the Sales group.

**Risk:** Privilege creep. Marcus no longer needs Sales access. If he misused it, or his account was compromised, Sales data would be exposed. This breaks least privilege. 

![Marcus is in both the HR and Sales groups](screenshots/before/05-marcus-both-groups.png)
![HR group members](screenshots/before/03-marcus-hr-group.png)
![Sales group members](screenshots/before/04-marcus-sales-group.png)

**Fix:** Removed Marcus from the Sales group and kept his HR access.

**Proof:** His group list shows only HR, the Sales group no longer includes him, and the audit log records the removal.

**Lab note:** Both groups were assigned during setup to simulate a past transfer, so the audit log shows them added at the same time.

![Marcus is only in the HR group](screenshots/after/19-marcus-hr-only.png)
![The Sales group no longer includes Marcus](screenshots/after/20-sales-group-after.png)
![Audit log showing Marcus removed from a group](screenshots/after/21-marcus-audit-log.png)

## Finding 3: Help desk technician is a Global Administrator

Priya's job is to reset passwords for regular staff, but her account had Global Administrator, which can manage all of Entra ID.

**Risk:** Excessive privilege. If Priya's account were compromised, an attacker would control the whole tenant and could reset passwords, create new admins, and turn off security settings.

![Priya has the Global Administrator role](screenshots/before/06-priya-global-admin.png)

**Fix:** Assigned Helpdesk Administrator, then removed Global Administrator. I chose Helpdesk Administrator over User Administrator because Priya only needs to reset passwords, not create users or manage groups.

**Proof:** Signed in as Priya, a password reset worked, but creating a new user was blocked. The audit log records the Global Administrator removal and the password reset.

![Helpdesk Administrator is Priya's only active role](screenshots/after/22-priya-helpdesk-role.png)
![Priya can reset a regular user's password](screenshots/after/23-priya-password-reset-allowed.png)
![Create new user is grayed out for Priya](screenshots/after/24-priya-create-user-blocked.png)
![Audit log showing the role removal and password reset](screenshots/after/25-priya-audit-log.png)

## Finding 4: New hires have no accounts

HR shows Jordan (RI513777) and Sofia (RI314718) started on December 22, 2026. Neither appeared in the Entra ID user list, and sign-in attempts with their usernames failed.

**Risk:** New hires can't work on day one. Coworkers may share their logins to help, so the logs would no longer show who really did what. 

![User list without Jordan or Sofia](screenshots/before/07-all-users.png)
![Failed sign-in for Jordan](screenshots/before/08-jordan-no-account.png)
![Failed sign-in for Sofia](screenshots/before/09-sofia-no-account.png)

**Fix:** Bulk created both accounts from a CSV file, added them to the Sales group, and assigned Jordan a license.

**Proof:** Both users appear in the Sales group and signed in successfully. Jordan's audit log records the group and license changes.

![Bulk operation results showing the successful upload](screenshots/after/26-bulk-create-results.png)
![Jordan and Sofia are in the Sales group](screenshots/after/27-sales-group-new-hires.png)
![Jordan has one group and one license](screenshots/after/28-jordan-group-and-license.png)
![Successful sign-in for Jordan](screenshots/after/29-jordan-sign-in-success.png)
![Successful sign-in for Sofia](screenshots/after/30-sofia-sign-in-success.png)
![Audit log showing Jordan's group and license changes](screenshots/after/31-jordan-audit-log.png)

## Results

All four findings were fixed and verified with sign-in tests and audit logs.

## Problems I ran into

- **Weak passwords:** Some bulk create attempts failed, including one with a `WeakPasswordException`. I replaced the temporary passwords with long, random ones, and the next upload worked.
- **File name:** The bulk import did not work when the file name did not end in `.csv`. I renamed the file with the correct extension and uploaded it again.

## What I'd improve in a real company

- Trigger access changes from HR updates, so transfers and departures aren't missed.
- Schedule regular access reviews to catch privilege creep.
- Use temporary admin access through Privileged Identity Management (PIM) instead of permanent roles.
- Limit who can invite external users.
