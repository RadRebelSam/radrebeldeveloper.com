# Uptime monitoring plan, 2026-12-31

## Finding
RobotALP (owned, MCPHub-security-compliance) returned 0 monitored sites and 0 events.
Netumo (also owned for monitoring) was not checked: no Netumo tools appeared in that MCPHub group.

## One-time check, 2026-12-31 (one request per site, from this PC)
| Site | HTTP | Time | Certificate ends |
|---|---|---|---|
| radrebeldeveloper.com | 200 | 0.5s | 2027-03-13 |
| radrebelmarketing.com | 200 | 0.5s | 2027-02-21 |
| radrebelsam.com | 200 | 0.3s | 2027-02-20 |
| sharethismemory.com | 200 | 0.6s | 2027-02-18 |
| submit.sharethismemory.com | 200 | 0.7s | 2027-03-12 |
| nexusauditor.com | 200 | 0.9s | 2027-03-14 |
| app.nexusauditor.com | 307 to /auth | 1.3s | 2027-03-14 |
| app.ezystudio.com | 403 | 0.4s | 2027-02-25 |
| linkparlor.radrebeldeveloper.com | 200 | 1.0s | 2027-02-20 |
| verdict.radrebeldeveloper.com | 200 | 7.8s | 2027-02-06 |
| awesomex.radrebeldeveloper.com | 200 | 0.8s | 2027-03-07 |
| fundedstartuplist.com | 200 | 0.5s | 2027-02-19 |
| cottinaceramics.com | 200 | 0.6s | 2027-02-20 |
| littleclayworld.com | 200 | 1.2s | 2027-02-20 |
| minjiceramics.com | 200 | 0.6s | 2027-02-20 |

To look at: app.ezystudio.com answered 403 (cause not checked, may be bot blocking).
verdict.radrebeldeveloper.com took 7.8s (single sample, may be a cold start).

## Proposal (not done)
Add the 15 sites to RobotALP: uptime, SSL expiry and domain expiry checks, email alerts to the owner.
The connector tools seen are read and scan only, so monitors would be added in the RobotALP web app.
