# Changelog

What changed in StudioSpend, in plain language, newest first. Each release's section is also its release notes on GitHub. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions: `MAJOR.MINOR.PATCH`.

## [1.0.4] - 2026-12-16

### Changed
- **The free trial is checked with our license server.** While you're on the free trial, StudioSpend sends our license service a scrambled code made from your computer's hardware ID, about twice a day. It can't be turned back into the ID and is used only to remember when your trial started on this computer. It carries nothing about your plans or spend. If the check can't get through for 3 days while the rest of the internet works (for example a firewall or VPN blocking license.studiospend.com), live balances, alerts and the Make tab pause until it can, and Settings → License says what to allow. The trial's days keep counting meanwhile. A license is never affected. The privacy page (studiospend.com/privacy) lists it with everything else that leaves your computer.
- Deleting StudioSpend's data folder or its saved trial date no longer starts a new trial, and neither does exporting your data, wiping the app and importing it again. This protection starts once 1.0.4 has checked in during a trial.
- **Statement import asks when a payment could be the renewal.** If a line could be your plan's renewal or a separate purchase, the import says which payment it would replace and lets you choose Renewal or Top-up. This includes prorated charges labeled as subscriptions or renewals.
- Statement import turns down a file that shows another currency (a currency column or a €, £ or ¥ amount) instead of reading it as dollars, whatever the currency column is called.

### Fixed
- **A plan you switch to on a platform no longer keeps the old plan's price.** When a connected platform reports a different plan than you entered (say ElevenLabs Starter to Creator), its row in Accounts now says Spend still has the old plan and offers **Update**, instead of showing the old price as current. Updating sets the new plan's regular price and, for a monthly plan, moves the next renewal to the day the platform resets your credits. It also asks what you were charged for the switch today: a first-month deal or a prorated charge is saved as a one-off payment, so the plan keeps its regular price.
- **A wrong date from our server can no longer expire a license.** One price-table download dated far in the future could make a paid license look expired (since 1.0.3). The app now needs a second, consistent answer before it believes a date that far off, and repairs one saved earlier.
- **A renewal paid a day or two early is no longer also counted as still due** on Spend or in the budget alert.
- **An update that was interrupted can't stop the app opening.** If an older version stopped part way through updating your ledger, StudioSpend now finishes the missing steps instead of failing at startup.
- **Sign in to all no longer skips a platform.** If a sign-in you had closed finished while Sign in to all was running, it used to jump past the platform you were on.
- Reopening a platform sign-in keeps “Type it in instead” available even if the earlier sign-in finishes.
- **No false "signed out" alert after signing in again.** If you signed in again while StudioSpend was checking your platforms, an old "sign-in expired" answer could be filed under your new sign-in, and the real alert later went unsent.
- **Adding a pay-as-you-go wallet can't make a second one.** If StudioSpend added a connected API wallet by itself while its form was open, saving the form now updates that wallet instead of adding another.
- **Statement import: yearly receipts stay yearly when the price changes.** Two receipts a year apart at different prices used to make a monthly plan at the newer price.
- **Statement import: a new price on a renewal date is counted once.** A charge at a new price on the day StudioSpend already recorded the renewal now replaces that renewal instead of being added beside it.
- If StudioSpend records a renewal while its statement is open, import asks you to review the new payment before saving a receipt that would cover it.
- **Statement import: a top-up near a renewal no longer counts as the renewal,** and a small add-on no longer sets a renewal date for a plan that has none.
- **Statement import: importing the same statement again adds nothing twice,** including payments an earlier version saved as a different kind.
- **Statement import: a yearly plan stays yearly** when you made a small purchase between its two yearly payments.
- **Statement import: a renewal that posts a day or two early is counted once.**
- **Statement import: a payment a few days from one already imported is no longer hidden.** It used to be greyed out as already recorded, even when it was a second purchase. It's now shown unticked, with the payment it looks like, so you can add it.
- **Statement import: a year of monthly payments at different amounts stays a monthly plan,** even when the first and last month cost the same.
- **Statement import: a plan first created from a credit purchase gets its price and renewal date** from the subscription payments in a later statement.
- Statement import reads a file whose currency column comes before its amount column.
- **Statement import: charges a few days apart are all matched.** Two charges already recorded and two statement lines a few days later no longer leave a third, duplicate charge.
- **Statement import: a dollar charge never lands on a plan in another currency,** and a charge in another currency no longer hides a dollar one as a duplicate.
- A platform and its API wallet with a real problem now show under *Needs you*, even if one of the two is also signed out. When every signed-out platform is there, you can use *Sign in to all* in that section.
- A message at the bottom of the window that replaces another now stays its full 6 seconds.

## [1.0.3] - 2026-12-09

### Added
- **Manage your subscription from inside StudioSpend.** Settings → License has a new **Manage subscription** link. It opens your billing page in your browser: sign in with the email you paid with and Paddle sends you a link. There you can cancel, update your card or download invoices, without finding a receipt email. The app sends nothing about your license.
- **Sign in to all.** When several platforms have signed you out, one button takes you through signing in to each of them in turn.
- **A heads-up before a platform signs you out.** A few days before a platform usually ends your sign-in, its row in Accounts says so and offers **Sign in now**, and your Mac gets one alert. Signing in early restarts the platform's clock, so its balance never stops updating.

### Changed
- **Adding a platform is easy to find.** Accounts has an **Add a platform** button at the top, and Spend has the same button just under your monthly total, in place of its small *Add* link. After you save, StudioSpend says what it added and shows you the new row. Pick a platform with its own sign-in, or a pay-as-you-go wallet, and you go straight to connecting it; a plan that needs an API key offers that at the top of its form. Once connected, StudioSpend adds the plan it reports when it recognises it, or shows you the form with the live balance to finish. **Type it in instead** skips connecting. A platform already on your list that isn’t connected offers sign-in at the top too, and so does one whose sign-in has expired or whose key was refused, instead of showing its old figures as live.
- **You can edit or remove a platform from Accounts.** Each platform under *Entered by you* has an **Edit or remove** button; **Remove** (which was called Delete) is at the bottom of the form, with Undo. Disconnecting a platform only stops reading its balance; this is how you take it off your list.
- **You can't add a platform twice by accident.** The Add a platform list marks what's already on your list, and choosing one opens your entry. If you really have two plans there, you can still add the second. The box showing your connected balance now says what's left, as Accounts does.
- **Make says what each plan has and what it can still make.** Under *Paid plans*, each row now gives the platform's own figure and about how many of its main job that covers ("62,044 credits · ≈ 62 min of voice · rolls over"). The line about unused credits at the top now fits the plan it describes, instead of always saying they roll over.
- **A platform signing you out no longer looks like an error.** Each platform ends sign-ins on its own schedule (Black Forest Labs about every week, VEED and Recraft about every 2 weeks, Runway and Runware about once a month). Accounts now lists these under "Signed out", keeps the last balance visible but dimmed, and has one Sign in button instead of a warning. When you first connect one of these platforms, StudioSpend tells you how often it will ask.
- Black Forest Labs now reads "Signed out" when its sign-in ends, instead of "Not updating".
- A platform that doesn’t share usage on your plan now sits with your live accounts instead of under "Needs you".
- The "signed you out" alert is sent once per sign-in instead of once a day while it stays signed out.

### Fixed
- **Restarting a cancelled plan no longer records old charges.** If its next charge date has passed, the date is cleared for you to set again, instead of a payment being added for every month since.
- **Pollo AI balances update again.** Pollo renamed the way its sign-in reports your credits, and StudioSpend now reads the new one. You don’t need to sign in again.
- **Renewal dates no longer slip after a short month.** A plan billed on the 31st now shows 28 February and then 31 March, instead of staying on the 28th. The same goes for yearly plans on 29 February, statement imports and dates learned from your balance. When your next charge is the last day of a short month, such as 30 April, adding or editing the plan asks which day you usually pay.
- **Statement import gets yearly and pay-as-you-go plans right.** A plan you already entered keeps its own billing cycle, so one charge on a yearly plan no longer sets a renewal a month later. An add-on between two yearly charges no longer turns the plan monthly, and the plan's price is the amount that repeats, not a one-off add-on, unless a new amount arrives on your billing day (a price change). One charge for a whole year is read as a yearly plan. Amounts written with a decimal comma (12,99) are no longer read a hundred times too high. Top-ups for pay-as-you-go platforms such as OpenRouter are recorded as top-ups on a balance, with no renewal date. A charge on your statement now replaces a renewal date StudioSpend only guessed from your balance.
- **No more double renewals after a statement import.** When a plan renews, a charge you already imported for it (the same amount within 3 days) counts as that renewal instead of a second one being added.
- **A top-up no longer hides a renewal.** A top-up the same size as your plan's price, close to the renewal date, used to count as that month's payment.
- **Signing in while adding a platform no longer adds it twice.** If you sign in from a form you have open, nothing is added behind your back: the plan is added once, when you press Save.
- **Statement import with two plans on one platform.** Each charge goes to the plan with that price, and you can pick another plan for it before adding.
- **Yearly plans no longer get a guessed renewal date.** Many yearly plans refill credits every month, so a refill can't say when the year renews; StudioSpend now leaves the date for you to enter (or for a statement import to fill).

## [1.0.2] - 2026-11-15

### Added
- **A diagnostic report for support.** When something isn’t working, Settings → Help & feedback can save a text file with StudioSpend’s own technical log, what’s connected and what each platform last answered. You see the whole file before it’s saved, and nothing leaves your computer unless you attach it to your message. It never contains balances, charges, keys or account names.

### Changed
- Security hardening from an independent review of sign-in, updates and the Claude connector. Nothing you do changes; the review found no issue affecting your data.
- A connection problem is now described in plain words and can never include details from your platform account.
- When a platform doesn’t share usage on your plan, Accounts and the Connect sheet say so plainly, with no "Error details" section.
- The Claude connector starts only a StudioSpend app whose signature it has checked.

## [1.0.1] - 2026-11-06

### Added
- **A way for AI platforms to ask to be added.** Settings → Help & feedback has a new choice, "I run an AI platform", for platform teams who want StudioSpend to read their plan. It sends nothing about your app or accounts.

### Changed
- Security and reliability improvements, including updated connection libraries and tighter limits on what the app's window can load and open.

### Fixed
- On Windows, an update could stop with "Error opening file for writing" if StudioSpend hadn't finished closing. The installer now waits for it.
- A license key already on two computers now says so plainly when you try it on a third, and tells you what to do.

## [1.0.0] - 2026-11-04

The first full release, for Mac and Windows. Free for 30 days, then $5 a month or $45 a year.

### Added
- **See what you can still make at a glance.** Each job on Make shows how many you can make with what you have left, and picking one turns the big figure into that count, still with what you've paid for and not used yet alongside it.
- **StudioSpend for Windows.** A signed installer for Windows 10 and 11 (64-bit), with the same app, the same license, and in-app updates.
- **Connected plans add themselves.** When you connect a platform that reports its plan, and StudioSpend knows that plan's price, it goes straight onto Spend ("Added Runway Pro to Spend · $35/mo", with Undo). Anything it can't price, a platform that reports no plan, and developer API wallets still wait for you as cards, which now appear as soon as you connect instead of after every account refreshes, and lead Spend until your first plan is added.

### Changed
- Tags such as "Trial ends", "Smaller plan" and "Pay as you go" are one size larger, so they're easier to read.
- **Pay less speaks in videos and images, not credits.** A plan that would fit you better now says how much you use and what the other plan covers in jobs ("You make about 15 videos a month; Standard covers about 22"), or in dollars when StudioSpend can't tell what the credits went on.
- **Make shows every plan you entered, in two lists.** *Paid plans* keeps the dollars that add up to the total at the top ("8 plans counted"). Under it, *Also tracking* lists everything else (free plans, a plan with no balance yet, one StudioSpend can't price): the credits each one last reported, never dollars, and a link to the one step that would count it (*Change plan* for a plan entered as free, *Connect* or *Add balance* for one with no balance yet). It's open; fold it from its heading and Make remembers. Their credits still count when you pick a job. A plan with under a dollar left reads "< $1" instead of "≈ $0".

### Fixed
- Signing back in is needed less often. A platform that renews your sign-in can no longer lose the renewal to a slow answer or a failed save, and a Reconnect you don't finish no longer signs you out.
- A platform that stops answering no longer holds up that platform's balance until you restart, and Connect no longer spins forever if the sign-in page never returns.
- Warnings on Accounts now say what actually happened and offer only what can help, with the error details right there. Account details in a platform's reply are removed before they're shown.
- Clicking the "Plan" caption in the plan form no longer sets the plan to Free at $0.
- A very long error reply from a platform can no longer crash the app.
- A mistyped license key no longer ends your free trial. It's turned down with the reason, and the trial carries on.
- A license whose subscription has ended now offers Subscribe again, instead of only "Open License".
- A Mac clock that was once set ahead no longer locks a paid license or ends the trial for good; it's corrected once the clock is right again.
- If the app's data folder is deleted but your license key is still in the keychain, StudioSpend checks the key instead of showing the trial.
- A slow or stuck update download no longer holds up balances, alerts and the daily license check.
- When the Claude connector is paused, Claude now says why (trial over, a license that needs attention, or a build that stopped), instead of always "your trial has ended".
- The Ideogram API row on Accounts says what you were billed once ("$11.60 billed this month · API account, not your plan"), instead of "Usage-billed", a "Billed usage" tag and "USD billed billed".
- A free trial's credits no longer count as money that could reset unused. Alerts, the monthly recap and Claude's answers now say nothing is at risk while a plan is on trial, as the Make tab already did.
- A trial in Spend's "Coming up" list is no longer cut off in a narrow window: the full name shows, with a "Trial ends" tag beside it.
- Small tags such as "Trial ends", "Few left" and "Pay as you go" no longer disappear when you point at their row.
- *What it really cost* no longer treats a plan on a free trial as paid for: it says nothing has been paid yet, instead of claiming each job really cost several times its price.

## [0.3.0] - 2026-10-29

### Added
- **Use StudioSpend inside Claude.** Settings → Claude → *Add to Claude* installs a small extension in Claude Desktop (two clicks). Then ask Claude what you have left, what's about to expire, and where to make a video, image or voice track. It reads from your Mac only and can't change anything. Claude Code users get a one-line command. (Needs this version or newer.)
- **Move to another Mac.** Settings → Your data → *Move to another Mac* carries your plans, payments, recent balances and settings to your second Mac in one passphrase-locked file. Importing replaces what is on that Mac after saving a safety copy, which you can undo for 30 days. Platform sign-ins never travel: reconnect them on the new Mac from a checklist.
- **Updates inside the app (Mac).** About twice a day StudioSpend checks whether a newer version exists. If one does, it downloads quietly, checks the download is genuinely ours, and shows "StudioSpend X is ready" with a **Restart to update** button. Nothing installs or restarts until you click, and *Later* hides the note until next launch. Settings → General → Updates has *Check now* and a switch to turn the automatic check off. This build is the last one you need to install by hand.
- A new look (the "Exchange" design): slate and ultramarine, split-flap figures, a reversed-out *Spend* total and *Use these first* board, and a first-launch splash.
- Monthly recap and "no alerts yet" screens read more clearly; the mini dash follows Light/Dark.

- **Runway API wallet.** If you also buy Runway API credits (dev.runwayml.com), add them under Runway as a second wallet: they are a separate pool from your plan. Claude's answers now say when a platform has an API wallet StudioSpend is not reading.

### Changed
- **Make is the new home screen, and it leads with money.** It shows what you've paid for and haven't used yet, in dollars, how much of it could reset unused, and the one place to use first, with a button to open it. Below it, every plan in the order its credits reset; tap a job (video, image, voice…) and the same list shows where to make it and what each one costs in credits. The app now opens on Make once you've set up.
- **Spend shows how to pay less**: plans that would fit you better (savings per month), the same model cheaper on another plan you have, and what each plan's credits really cost.
- **Account bars now show what's left** (they showed what was used), with the part that could reset unused marked in yellow. API wallets say plainly that they aren't your plan.

### Fixed
- Runway credits you bought (which never expire) are no longer counted as money about to go unused; only the plan's own credits can.
- A fresh sign-in now clears its old error immediately, and an expired sign-in keeps the platform's own reason.
- VEED sign-in discovery no longer fails on the platform's address redirect.

## [0.2.0] - 2026-09-24

The first beta: spend ledger and renewals, Make tab (what your credits can still make), live balances from platforms' official sign-ins, alerts for credits about to expire, statement import, CSV export, trial and license.
