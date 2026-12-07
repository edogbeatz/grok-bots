# Bug: Revoke allowance modal has no amount field, no confirm step, and the period has ended

Reported: 2026-11-30 11:34 (Asia/Yerevan, UTC+4), by Edgar
Env: reported as dev.zappi.money (staging). The pot shown is potencldy.
Screenshot: bug-revoke-allowance-modal.png (kept on the box only; not copied into this repo)

## Steps
1. Open the potencldy pot page and scroll down to Allowance.
2. The card says "Period ended" and "This allowance period has ended." It has an Edit button.
3. Press Edit to remove the allowance.

## Actual
- A "Spending limit" modal opens. Its body says "How much this agent can spend before asking again."
- The modal has no amount field, no period picker, no current-limit value, and no Save button.
- The only control is "Revoke allowance", plus a close button (X).
- The allowance cannot be removed. (Edgar: "While trying to remove the allowance I'm getting this.") The exact result after pressing Revoke allowance is not captured yet. NEEDS CONFIRMATION: an error, no effect, or a silent fail?

## Expected
- An allowance whose period has ended should either show as revokable with a clear confirm step, or offer "Set new allowance" (amount + 24 h / 7 d / 30 d).
- The Edit modal should show the amount and period fields that its own copy describes.
- Revoke should succeed and confirm, or show a clear error.

## Related findings (same session)
- The attached pots (potencldy, ex-1) show no disconnect/detach control, although both are attached to one spender key (fingerprint redacted).
- The Allowance section was first reported as missing.

## Bug 2: Allowance section missing from the normal pot page
Reported 2026-11-30 11:34 (Asia/Yerevan), by Edgar.
- Opening the pot page through the normal app navigation (no deep link) shows no Allowance section.
- The section only shows up with the direct link `/account/pots/<potId>#pot-allowance-policy`.
- Expected: the Allowance section is always on the pot page, with no deep link needed.
