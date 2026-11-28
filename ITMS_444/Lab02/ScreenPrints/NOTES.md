# Lab02 notes: bugs found and fixed

The code was not fully working (errors keep popping up, which was intended for this lab), so I read it and fixed these four bugs listed below:

| # | File | Problem | Fix |
|---|------|---------|-----|
| 1 | terraform/modules/secure_bucket/main.tf (line 79) | Conditional with different result types (empty list vs. list of 3 policy statements), so terraform plan failed | Replaced with try(jsondecode(...).Statement, []) |
| 2 | terraform/policies/*.json.tftpl (3 files, 7 places) | Stray spaces inside IAM action names and template variables (for example "iam:EnableMFADe vice", "$$ {aws:username}"), which AWS would reject as malformed policies | Removed the spaces |
| 3 | terraform/storage.tf | count in the S3 logging resource depended on a value only known after apply ("Invalid count argument") | Pass the known bucket name (local.log_bucket) and add depends_on = [module.log_bucket] |
| 4 | app/services/web/app.py, guard() | A request to an unknown URL such as /favicon.ico cleared the session, so the MFA sign-in always bounced back to the login page | Added None (unknown endpoint) to the list of paths that skip the sign-in check |

## Result with the Fix
- 177 unit and static tests pass.
- terraform apply created 163 resources, and the console works.
- The dashboard lists 10 onboarded employees.
- Screenshots are in this folder.
