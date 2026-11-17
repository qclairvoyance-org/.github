## What & why
<!-- Briefly describe: the problem and the approach. Not a list of files. -->

*Related Issue / Ticket:* Zoho: #<PREFIX>-I<number> [link] <!-- copy from the work item, e.g. #QSH-I142; several: #QSH-I142,#QSH-I150 --> 

## How to test
<!-- Steps a reviewer can follow, or "covered by CI: <job names>". -->

## Screenshots / logs
<!-- UI changes: before/after. Behaviour changes: relevant log lines. Delete if N/A. -->

## Risk & rollback
- [ ] Touches auth, crypto, licensing or customer data
- [ ] Changes build or deploy (Jenkinsfile, Docker, Helm, workflows)
- [ ] Changes an API, protocol, config format or DB schema
- [ ] Breaking change (title has `!`, release notes updated)
- [ ] None of the above

Rollback plan: <!-- revert this PR | feature flag `x` off | migration down script -->

## Checklist
- [ ] Self-reviewed the diff
- [ ] Tests added/updated (or explained why not)
- [ ] Docs/README updated (if behaviour or setup changed)
- [ ] No secrets, keys, certificates or `.env` files committed
- [ ] Under 400 changed lines, or split explained above
