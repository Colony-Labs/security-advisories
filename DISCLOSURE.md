# Disclosure policy

Colony Labs reports vulnerabilities to the vendor first and publishes only after a fix or after the disclosure date set in the report.

## What we test

- Software and files we own or installed ourselves, on our own machines or on throwaway virtual machines and CI runners.
- Public endpoints only as a normal client would use them. No load tests, no access to other people's accounts or data.

## What we do not do

- Build or publish weaponized exploits. A report shows the flaw with the smallest proof that the vendor can reproduce.
- Run malware samples on a machine connected to our own accounts.
- Contact attacker infrastructure.
- Keep live malware samples in a repository. We store hashes and the source of a sample instead.

## Reporting

1. We send the report to the vendor's security contact: the address in `security.txt`, a bug bounty program or a published address.
2. We copy the national CERTs at once when players are at risk right now, otherwise when the vendor does not answer.
3. We set a disclosure date in the report, send it to the vendor and the CERTs, and record it in the advisory.

## Embargo

- Nothing about a reported finding goes public before its disclosure date: no post, no hint and no repository or organization name that points to it.
- If someone else publishes the same flaw first, we tell the vendor and may publish our report the same day.
- If the vendor ships a fix early, we check it, then publish.

## Credit

The member who found the flaw is credited as the reporter. Members who confirm or extend it are credited as such in the advisory.
