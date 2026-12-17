# Client portal for interior design projects

[Deutsch](README.md) · **English**

**Live in production · Access by invitation**

https://github.com/user-attachments/assets/e9cc1965-a2dc-44c6-99ec-33a1ca9768f1

*Client portal tour · 44 seconds*

The rendering and drawings in the trailer come from a real project. The project, client and electrician have fictional names in the demo.

Built for interior designer Alena Zhernovaya, the portal organizes drawings, photos, videos and material schedules by project stage. Administrators share selected documents. Clients can review files in a browser, annotate a specific detail on a plan and see the status of each decision. Project administration is available in the browser and in a macOS app.

An administrator invites participants by email and sets permissions for each person and project. For example, a client can mark the preferred position of a socket on a drawing and agree to the revised design. The electrician can then receive just the approved plan to download for use on site. Administrators can also share agreed drawings and material schedules with specialist consultants and contractors.

## Architecture and stack

| Area | Implementation |
| --- | --- |
| Interface | HTML, CSS and JavaScript. Responsive file gallery, PDF and image previews, drawing annotations and role-specific actions. |
| macOS | Packaged launcher with a local Python helper and a browser-based interface. |
| Backend | Node.js 20 HTTP API. On each protected request, the server checks the session and the permission required for the requested action. |
| Accounts and authentication | Single-use email invitations. Node.js hashes passwords set through the portal with `scrypt` and a random salt per password, then compares hashes in constant time. The portal rate-limits sign-in attempts and password reset requests. |
| Browser sessions | Signed JSON Web Tokens (JWTs) with an expiry time. Over HTTPS the session cookie uses `Secure`, `HttpOnly` and `SameSite=Lax`. The server also checks the origin of state-changing browser requests to guard against CSRF. |
| Authorization | Separate administrator and participant accounts. The API combines a participant’s role in each project with permissions for the project, individual files and material folders. |
| Persistence | PostgreSQL 16 stores project records, grants, comments and approval status. Uploads and previews use separate persistent file storage. |
| Documents | PDF.js in the browser. Poppler and ImageMagick for server-generated previews. |
| Email | Microsoft 365 via Microsoft Graph and OAuth 2.0 for invitations, password resets and notifications. |
| Hosting and delivery | Ubuntu on Hetzner, Docker Compose and Caddy for HTTPS. GitHub Actions for CI and deployment. |
| Quality assurance | Node.js Test Runner for automated functional and API tests. Playwright covers selected sign-in, sharing and gallery workflows in the browser. |
| Backups | Schedule backups or start them from the admin panel. A cron job creates backups with `pg_dump` and `tar`. Verified copies are encrypted with `age` and transferred to a second server with `rsync` over SSH. |
| Availability monitoring | External HTTPS and database checks run on a systemd timer and send automatic Telegram alerts when the portal goes down or recovers. The portal server checks the studio website via cron and reports its status changes through Microsoft 365 and Telegram. |
| Development tools | I used OpenAI Codex as an AI assistant for development and deployment. |

## Authentication and access

### Invitations, sign-in and account recovery

1. **Invitation.** An administrator assigns a participant to a project and sends a single-use link to the email address on file. The link expires after seven days. Redeeming it demonstrates possession of the link. The portal does not verify the recipient’s legal identity.
2. **Activation.** When the participant sets a password, the server rechecks that the invitation is valid and unused, the account is active and at least one project grant remains. Activation invalidates the link and starts the first session.
3. **Subsequent sign-ins.** Participants use their email address and password. The server checks the session signature, expiry and current account status. After a password change, the server rejects older sessions on the next protected request.
4. **Password recovery.** The reset request returns the same message whether or not an account exists. For eligible accounts, the portal sends a signed link that expires after 30 minutes. A successful reset invalidates earlier reset links and requires a fresh sign-in.

### Who can make each decision?

| Participant | Permissions within a project |
| --- | --- |
| Administrator | Grants and revokes access to selected documents or an entire project and gives final approval. |
| Client | Can comment on and mark up accessible drawings, agree to individual files or material selections and withdraw that agreement until final approval. |
| Consultant or contractor | Can ask questions directly on shared drawings. Permission to download a drawing does not confer authority to sign off on the client’s behalf. |

The two file access levels are **view** and **view, print and download**. The API checks current permissions even when someone follows a direct link to a file or preview from an email.

Removing access to one project leaves other project grants intact. Disabling an account or revoking its last project grant causes the server to reject an existing session on the next protected request.

### Security assessment and limitations

**Document access.** Restricting each participant’s access and checking individual files on the server support the [OWASP principle of least privilege](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). Automated HTTP tests check that saved links stop working after access is revoked. The portal cannot recall copies already saved or prevent screenshots in view mode.

**Account security.** Password sign-in is single-factor. The activation email does not supply a second factor, so this sign-in flow falls short of Authentication Assurance Level 2 (AAL2) in [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html).

**Next steps.** The priority is phishing-resistant multi-factor authentication for administrators, such as a passkey that requires a PIN or biometric check on the device. Further improvements would include screening new passwords against a list of compromised passwords and aligning the [scrypt work factors with OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html#scrypt).

*This assessment covers application code and automated tests. An independent security audit was outside its scope.*

## Operations and recovery

### Scheduled and on-demand backups

Administrators can enable automatic backups under **Settings → Server backups**. The schedule supports daily, weekly, monthly and multi-month runs. Start times use the Berlin time zone. **Back up now** requests an additional backup from the same service. The interface shows progress and the time of the last successful backup.

The server-side job uses `pg_dump` for PostgreSQL and compressed `tar` archives for project files, the running application release and the server configuration needed for recovery. SHA-256 checksums verify the complete backup set. A separate job encrypts the verified copy with `age` and transfers it with `rsync` over SSH to a second server, which validates the archive checksum.

Recovery restores the database and files together from the same verified backup set. A separate procedure covers rebuilding on a replacement server. Sign-in, project access and file previews can be checked in an isolated environment before production use.

### Monitoring and alerts

A systemd timer on a second server checks the portal over HTTPS twice a day. The health check covers database connectivity. A failed probe is retried. Confirmed outages and recoveries automatically trigger Telegram alerts. Additional operational checks track container status, disk usage and backup size.

In the other direction, the portal server checks the studio website's availability and integrity twice daily at configurable times. When the website has an outage or recovers, this check automatically sends both a Microsoft 365 email and a Telegram notification.

### Releases

GitHub Actions runs automated tests and deploys changes to private staging. The production workflow is triggered manually. It requests a fresh verified backup and checks application availability after deployment.

## Inside the portal

The screenshots show the English interface with synthetic projects, accounts, addresses and documents. Select a screenshot to open it at full size.

| Administration | Client view |
| --- | --- |
| [![Project overview with stages and file gallery in the administrator view](screenshots/admin.png)](screenshots/admin.png) | [![Shared project documents in the client view](screenshots/client.png)](screenshots/client.png) |

### Actions in the gallery

In the desktop mosaic, administrators can right-click a file to open the selection menu. The compact client view offers a file menu with the actions available for each shared file.

| Administrator context menu | Client context menu |
| --- | --- |
| [![File context menu with the available management actions](screenshots/admin-context-menu.png)](screenshots/admin-context-menu.png) | [![Shared file context menu with the available client actions](screenshots/client-context-menu.png)](screenshots/client-context-menu.png) |

### Sharing and discussing files

| Select multiple files | Choose recipients |
| --- | --- |
| [![Files selected in the gallery for bulk sharing](screenshots/select-files.png)](screenshots/select-files.png) | [![Demo recipients selected for sharing](screenshots/recipients.png)](screenshots/recipients.png) |
| **Set permissions per file** | **Review an email draft** |
| [![File permissions for viewing, printing and downloading](screenshots/permissions.png)](screenshots/permissions.png) | [![Email draft with recipients and links to the documents](screenshots/email-draft.png)](screenshots/email-draft.png) |
| **Comment on a drawing** | |
| [![Annotation and related demo comment on a sample floor plan](screenshots/drawing-comment.png)](screenshots/drawing-comment.png) | |

### Tracking decisions

Separate filters show which files the client has agreed to and which have final approval. Each decision has a date and time.

| Agreed with the client | Final approval |
| --- | --- |
| [![Gallery filtered to files agreed with the client](screenshots/agreed.png)](screenshots/agreed.png) | [![Gallery filtered to finally approved files](screenshots/approved.png)](screenshots/approved.png) |
