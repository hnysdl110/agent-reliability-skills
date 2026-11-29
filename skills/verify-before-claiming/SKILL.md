---
name: verify-before-claiming
description: Check the deciding facts at the source that settles them before stating a conclusion about a live page, a purchase route, a software download, or a scheduled report.
---

# Verify Before Claiming

## Name the claims that decide the conclusion

- List the claims the conclusion turns on before you state it, such as the live status of a page, the final total and shipping eligibility of a purchase route, or the edition, version, and login requirement of a download.
- Treat every deciding claim as unverified until its own check completes, and treat a check that is still running as no result at all.
- Never upgrade a weaker signal into a stronger claim, and never carry a claim across a different edition, route, platform, or installer.
- Hold the conclusion while any deciding check is still running, and report the check status instead of naming the answer.
- List the expected deliverable files for a scheduled report before you start it, so the completion check has a fixed list to test against.
- Treat a scheduled report as complete only when every expected deliverable file exists and reads back with its content; a work note or a screenshot is a step toward that file, never proof the file exists.

## Check a live deployment at its public URL

- Treat a page as live only when an external fetch of its public URL returns HTTP 200 and shows the new content.
- Treat a local file, a finished build, a pushed commit, and a deploy command that returned without error as steps toward live, never as proof of live.
- Push the change before you start the live check, and confirm the push succeeded with the commit or deploy identifier in hand.
- Fetch every public URL you will share or send, one by one, from outside the machine that built it.
- Record the URL, the HTTP status, the commit or version shown, and the time of the check beside each live claim.
- Report the deploy as pending while the push or the live check is still running, and stop the send when a URL returns 404 or stale content.

## Check a purchase route at the checkout

- Test the discount code in the merchant checkout and read the resulting total; open the checkout shipping options and look for the delivery country by name.
- Read the official promo terms for validity and expiry before you name any route cheapest.
- Compare two verified route totals side by side when the user can wait, and let the verified numbers decide.
- Ask the user to confirm the final total from their own screen before any payment step, since prices and codes change between the check and the tap.

## Check a software download at the vendor source

- Check the vendor download page and release notes for the exact version before you give any step, and read the edition name, the filename, and any account or registration requirement on that page.
- Treat marketing words such as standalone, portable, or direct as claims to check, never as proof, and check what the installer actually asks for on its first screen.
- Give the exact download link, the exact filename, and the exact version in the step the user will click, and never give a version from memory when two versions have already appeared in the same thread.
- Recheck the vendor source after the user proves a download or login claim wrong, before you offer another edition of the same product.
- Stop recommending variants of the same product after a second proven wrong claim at the same gate, and switch to a different product or route that is verified.

## Report only what the checks showed

- State only what the checks showed, and cite the check beside each conclusion, such as the total the checkout displayed, the shipping list that lacked the country, or the HTTP status the live fetch returned.
- Label anything untested as an estimate and name the check that would settle it, since an estimate never becomes a recommendation on its own.
- Name exactly what you could not verify when a checkout, vendor page, or public URL is login-walled or blocked, and ask the user for the one check only they can run.
- Own an error plainly in one turn when the user catches it, with no defensiveness, then restate the position from the verified checks and let one correction end the exchange.
