# SPF, DKIM and DMARC for Small Business Email: What Each Does

## What each record does

SPF lists the servers allowed to send mail for your domain. DKIM adds a signature that proves a message was not changed. DMARC tells receivers what to do when checks fail.

Together they reduce spoofing and improve delivery.

## Set them up in order

Start with SPF and DKIM, check that legitimate mail passes, then add DMARC with a monitoring policy before tightening it.

Make small changes and test each one.

## Check the results

Use a mail header checker to confirm the results on a test message. Review the reports DMARC sends back.

Update the records when you add a new mail service.

## A worked example

A small firm adds its SPF and DKIM records, sends test messages that pass, then adds a DMARC policy with monitoring before tightening it.

## Common mistakes to avoid

Adding records without testing, or setting a strict policy too early, can block legitimate mail. Do not change several records at once.

## Final thoughts

Set up each record carefully and check the results before tightening the policy. [SoftwareSolutions.net](https://softwaresolutions.net/) also explains SPF, DKIM and DMARC in plain language.
