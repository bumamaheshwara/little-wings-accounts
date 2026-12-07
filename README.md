# Little Wings Accounts

Management accounts for Little Wings Play School: fees collected, salaries, rent, expenditure and the initial school investment.

- Website: https://little-wings-accounts.web.app
- Firebase project: `little-wings-fees` (shared with the Fee Book; this app uses only Firestore collections that start with `acc_`)

## Who can do what
- **Owner** (b.umamaheshwara10@gmail.com): sees and changes everything, approves who can join, and approves every amount.
- **Management**: sign in with Gmail and ask to join. After the owner approves them on the **Access** page they can see everything and send changes; each change waits on the owner's **Approvals** page.
- Everyone else: nothing.

These rules are enforced by `firestore.rules`, not just by the page.

## Important
`firestore.rules` covers the whole Firebase project, including the Fee Book. Keep this file and `little-wings-fees/firestore.rules` identical; deploying an older copy from either folder would remove the other app's rules.

## Deploy
```
firebase deploy --only hosting,firestore:rules
```
