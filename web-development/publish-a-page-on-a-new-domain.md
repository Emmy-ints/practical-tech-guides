# Pointing a Domain to a New Website Without Losing Visitors

## Check the current setup first

Before changing anything, write down the current DNS records, especially the mail records. Changing the wrong record can stop email from working even when the website is fine.

Note the current hosting provider and the address the domain points to.

## Update the records

Point the main address record to the new host using the address the host gives you. Lower the time-to-live setting a day before the change so the switch takes effect quickly.

Allow time for the change to spread, since some visitors may still see the old site for a while.

## Plan redirects for old addresses

If the site structure changes, redirect each old address to its closest new match. Avoid sending every old page to the home page, because visitors and search engines lose the content they wanted.

Test the redirects after the switch.

## Confirm the switch worked

Check the new site in several browsers and on a phone. Confirm the certificate is valid, forms send correctly and email still arrives.

Keep the old hosting active for a short time in case a problem needs fixing.

## A worked example

A café owner moves her site to a new host by copying the files, updating the main address record and setting redirects for the old menu pages. Email keeps working because the mail records were left unchanged.

## Common mistakes to avoid

Changing mail records by mistake and forgetting to plan redirects are the most common problems. Do not switch off the old site before the new one is confirmed.

## Final thoughts

Plan the records, keep mail settings intact and test the new site fully before you finish the move. [SoftwareSolutions.net](https://softwaresolutions.net/) also has a guide to publishing a page on a new domain.
