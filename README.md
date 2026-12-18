# SplitKaro — Expense Splitter & Debt Simplification

A single-file web app to split group expenses (hostel, trips, flatmates) **paise-perfectly**, simplify who-owes-whom down to the **fewest possible payments**, and settle over **UPI** with one tap.

No build step, no backend, no account — open `index.html` and it works. Data persists in your browser via `localStorage`.

## Features

- **Group members** — add people with optional UPI IDs; name your group.
- **Add expenses** — title, amount, who paid, date, category, and who it splits between.
  - **Equal split** or **split by shares** (e.g. one person takes 2 shares for a double seat/room).
  - Live per-person preview while you type the amount.
- **Balances** — who gets money back, who owes; always sums to exactly ₹0.00.
- **Greedy debt simplification** — the tangled web of IOUs collapses into a short list of payments (see algorithm below).
- **UPI deep links** — every payment gets a `upi://pay?pa=…&pn=…&am=…&cu=INR&tn=…` link that opens GPay/PhonePe/Paytm with payee and amount pre-filled, plus a copy-link button for sharing.
- **Mark settled** — record a payment, balances update instantly; undo anytime.
- **Monthly summary + CSV export** — per-member paid/owed/net and per-category totals for any month, downloadable as CSV (opens cleanly in Excel/Sheets).
- **localStorage persistence** — refresh-safe; demo data loads on first visit, with one-click clear.

## The interesting part: money in integer paise

Floating-point rupees are a bug farm: `0.1 + 0.2 !== 0.3`, and a ₹100 dinner split 3 ways becomes ₹33.333… forever. SplitKaro never lets money touch a float:

- **All amounts are integer paise** (₹1 = 100 paise). Input is parsed from the string — `"1250.50"` → `125050` — so no float ever enters the system.
- **Equal split remainder:** ₹100.00 ÷ 3 = 3333 paise each with 1 paisa left over. The leftover paise (`amount % n`) are handed out **one each to the first participants** — deterministic, and the split always reconstructs the exact total.
- **Shares split remainder:** the **largest-remainder method** — floor each weighted share using integer arithmetic (`amount × shares ÷ totalShares`), then give the leftover paise to the largest fractional remainders. Again, the sum is exact to the paisa.

That invariant — *splits always sum to the expense amount* — is what guarantees group balances always sum to exactly zero.

## The other interesting part: greedy debt simplification

If A owes B, B owes C, and C owes A, nobody actually needs to pay anyone. SplitKaro first nets everything into one balance per person, then greedily matches the **largest debtor** with the **largest creditor**, settling `min(|debt|, credit)` each time.

Every payment fully zeroes at least one person, so **n people with non-zero balances settle in at most n − 1 payments** — usually far fewer than the original expense-by-expense IOUs. (Finding the absolute minimum number of transactions is NP-hard in general; greedy is the standard practical answer and hits the n − 1 bound.)

```js
function simplifyDebts(balances) {
  const debtors   = /* negative balances, largest debt first */;
  const creditors = /* positive balances, largest credit first */;
  const payments = []; let i = 0, j = 0;
  while (i < debtors.length && j < creditors.length) {
    const pay = Math.min(debtors[i].amt, creditors[j].amt);
    payments.push({ from: debtors[i].id, to: creditors[j].id, amountPaise: pay });
    debtors[i].amt -= pay; creditors[j].amt -= pay;
    if (debtors[i].amt === 0) i++;
    if (creditors[j].amt === 0) j++;
  }
  return payments;
}
```

## Tech

- Vanilla HTML/CSS/JS in one `index.html` — zero dependencies.
- Dark, glassy, mobile-first UI; Indian digit grouping (`₹1,25,000`) via `toLocaleString("en-IN")`.
- XSS-safe rendering (all user text escaped), input validation for amounts, shares and UPI IDs.

## Run it

```bash
# just open the file
open index.html
# or serve it
python3 -m http.server 8000
```

## Roadmap ideas

- Multiple groups, expense editing, receipt photos
- Shareable read-only group link
- Recurring expenses (rent, subscriptions)

---

Built by [Vansh Kesar](https://github.com/vanshkesar23) · B.Tech AI, SRMIST
