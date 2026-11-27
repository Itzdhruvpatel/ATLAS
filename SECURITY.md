# Security policy

ATLAS is a security tool, so I treat bugs in it seriously. A bypass of the firewall counts as a vulnerability too.

## Reporting

Use GitHub's private reporting: open the **Security** tab of this repository and choose **Report a vulnerability**. Please don't open a public issue for a vulnerability.

Include what you did, what you expected the firewall to do, and what it did instead. A short attack document or request that reproduces it helps most.

I aim to reply within 7 days. This is a student project, so I can't promise faster.

## Supported versions

Only the latest commit on `main` gets fixes.

## Testing rules

- Attack the public arena as much as you like. It runs a scripted model on fake data, and everything in it is mocked.
- Run your own copy for anything heavier: the Docker image, the gateway, the red-team tools.
- Don't load test, scan or attack the live servers behind the arena. They run on free hosting with rate limits.
- Point the red-team tools only at systems you own or have written permission to test.

## Known limits

The README lists what the measurements do and don't show. No prompt injection defense stops every attack, and ATLAS doesn't claim to.
