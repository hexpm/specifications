# Incident Response

This document describes incident response procedures for the Hex ecosystem.

## Incident Classification

### Severity Levels

| Level | Description | Examples |
|-------|-------------|----------|
| Critical | Active exploitation, widespread impact | Registry compromise, malicious package spreading, code execution on a server |
| High | Significant risk, limited exploitation | Account takeovers, targeted attacks |
| Medium | Potential risk, no active exploitation | Vulnerability discovered, suspicious activity |
| Low | Minor issues, minimal impact | Policy violations, minor misconfigurations |

The level follows from the effect on the systems, not from the intent of the source. A test against production without permission is an incident of the level that its effect has, also when a security researcher runs it.

## Working Together

An incident of level Critical or High needs at least two people from the start. There is more to do at the same time than one person can: the fix, the credentials, the record, and the messages to the people who have to know.

There are no fixed roles. The people on the incident take what comes and what they are best placed to do, and tell each other what they took. The timeline shows who did what and who wrote to whom, so nothing is done twice and nothing is left out.

A public statement is read by the others before it goes out. That includes blog posts, CVE text, posts on social media, and talks and podcast recordings while the incident is open.

## Records

The team keeps two private records from the first minute.

**The incident record** is one document with the facts as the team knows them. The team corrects it when a fact changes. Each statement has one of three labels:

- **direct**: from logs, repositories, or mail that was sent or received
- **reported**: a statement by a person
- **inference**: a conclusion of the team

**The timeline** has one row for each event, with these columns: start time, end time, category, actor, event, evidence, source, and whether a follow-up is required. All times are UTC.

Rules for both records:

- Record the time at which a person first saw an alert, and the time of each action. The time of the first error alone doesn't show how fast the team responded.
- Mark each mail and message as a draft or as sent. A draft that the record shows as sent makes the team act on a promise that nobody made.
- Write "no access to user data is visible in the logs" and not "no access occurred", unless the logs can exclude it. Say which actions the logs can't show.
## Response Procedures

### Detection

- Monitoring alerts
- Error tracking
- User reports
- Security researcher reports
- Automated scanning

Error tracking finds an attack that causes errors in the application. An attack that causes no error is found only in logs.

### Triage

1. Assess severity and scope
2. Identify affected systems/users
3. Determine response urgency
4. Get a second person, see [Working Together](#working-together)
5. Start the incident record and the timeline

### Containment

1. Keep the evidence. Note the time of the last known-good state and make a point-in-time copy of the database. Export the logs of an instance before it is replaced.
2. Block every source of the attack. Search the logs for other addresses with the same requests, the same client or the same account, and block those too. An attacker often has a second address.
3. Deploy the fix before any restart. A restart of the vulnerable build starts new instances that the attacker can use.
4. Check that every instance runs the fix. Then replace the instances that ran the vulnerable build, because an attacker can have changed files on them.
5. Revoke compromised credentials, see [Credentials](#credentials).
6. Disable affected accounts (if necessary)
7. Block malicious packages

### Credentials

After code execution on a server, every secret that the server could read is compromised. That includes secrets in its environment, its files, its instance identity and the secrets of services that it can reach.

1. Take the secret inventory and mark each secret that the affected systems could read.
2. Rotate in the order of the damage that a secret allows: cloud access first, then the secrets that sign sessions and tokens, then the keys of external services, then the database and the remaining secrets.
3. Disable the old secret, and delete it when nothing uses it. A new secret next to a valid old one changes nothing.
4. Record the time of each rotation in the timeline.
5. State that all credentials are rotated only after a check against the inventory. Without that check, a secret that nobody remembered stays valid.

A compromised registry signing key is replaced as [Registry signing keys](../../registry-signing-keys.md#replacing-keys) describes, see [Compromised Registry Signing Key](#compromised-registry-signing-key).

### Eradication

- Remove malicious content
- Patch vulnerabilities
- Verify no persistence mechanisms

### Integrity Checks

1. Compare the database with the point-in-time copy from before the attack. Explain every difference.
2. Check every object in the package storage against its recorded checksum and its version history.
3. Check the configuration, the tokens and the event logs of the external services: the CDN, the cloud provider, the mail service and the code host.
4. Write down what the checks can't show. A comparison finds writes. It doesn't find reads.

### Recovery

- Restore normal operations
- Monitor for recurrence
- Communicate with affected users

### Post-Incident

- Complete the timeline and the incident record
- Identify the root cause
- Give each open follow-up in the timeline an owner
- Add the logging and the controls that the investigation lacked
- Publish a follow-up report when the investigation is complete
- Update this document and the [risk register](../sdlc/risk-register.md)

## Notifications

Whoever sends one of these records it in the timeline. Each row has a deadline that starts when the team knows of the incident.

| Who | When | How |
|-----|------|-----|
| Maintainers of the clients: Hex, Rebar3, Gleam | On the first day, if the registry, its signing key or a client is affected | A direct message on a channel that the person reads. Keep the list of channels current, because not every maintainer reads every chat service. |
| EEF CNA | On the first day | A CVE for the vulnerability, and cases for the same vulnerability class in other packages |
| EU authorities, under the Cyber Resilience Act | Early warning in 24 hours, a full notification in 72 hours, a final report in 14 days | The single reporting platform of ENISA. The company that operates the registry files the report. |
| Data protection authority | In 72 hours, if personal data can be affected | A personal data breach report to the authority of the country of the company that operates the registry |
| Affected users | With the first public report | Mail to the affected accounts |
| The public | As soon as the facts are stable, see [External](#external) | A post on the hex.pm blog |
| Network providers of the attack addresses | On the first day | An abuse report, see below |
| Other projects with the same vulnerability or the same attacker | When the team has indicators | The addresses, times and request patterns, so that the project can check its own logs |
| CISA | When a CVE is exploited | See below |

**Abuse reports.** A provider needs log excerpts as plain text, with the time zone, the timestamps, the source address, the destination address and the ports. Record whether the load balancer logs the source port, because a provider that shares one address between customers needs it.

**CISA.** The report form needs a login.gov identity. The other route is mail to `contact@mail.cisa.dhs.gov`, which opens a case. The address `report@cisa.gov` is no longer in operation. CISA lists a CVE in its catalog of known exploited vulnerabilities only for active exploitation, and it doesn't count security research or testing as that. It therefore asks how the attacker reached production. Collect that answer early.

## Communication

### Internal

- Incident channel for coordination
- Regular status updates
- Clear ownership and escalation

### External

- User notification when affected
- Public disclosure when appropriate
- Coordinate with reporters

Rules for public statements:

- Say what is confirmed and what isn't. Correct a statement in a later report when the facts change.
- Before a detailed description of the attack is published, check which related vulnerabilities have no fix. A description of one attack can show how to attack another package. Decide with the CNA what the report leaves out.
- Publish a first report when the containment is complete and the facts are stable. Publish the follow-up report when the investigation is complete.

## Specific Scenarios

### Compromised Maintainer Account

1. Disable account access
2. Revoke all tokens
3. Review recent publishing activity
4. Contact maintainer via verified channel
5. Consider retiring suspicious versions

### Malicious Package

1. Mark package/version as retired
2. Notify users who downloaded recently
3. Investigate publishing account
4. Document for community awareness

### Infrastructure Compromise

1. Follow [Containment](#containment): keep the evidence, block every source, deploy the fix, replace the instances
2. Assess the scope of access from the logs, and write down what the logs can't show
3. Rotate all credentials that the affected systems could read, see [Credentials](#credentials)
4. Run the [Integrity Checks](#integrity-checks)
5. Send the [Notifications](#notifications)
6. Full security audit of the affected services

### Compromised Registry Signing Key

1. Follow the steps for a replaced key in [Registry signing keys](../../registry-signing-keys.md#replacing-keys), in their order: publish a signing key list with the new key, sign every registry file with the new key, then publish a list that revokes the old key. A list that revokes the old key before every file has a new signature makes clients reject the files that don't have one yet.
2. Check every registry file and package against the records, see [Integrity Checks](#integrity-checks)
3. Tell the maintainers of the clients

A compromised intermediate key or root key follows the same document. Only a root key needs a release of every client.
