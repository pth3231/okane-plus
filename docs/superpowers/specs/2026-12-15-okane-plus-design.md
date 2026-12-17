# okane-plus design: repo rules and core app (v1)

Status: **approved**

## Intent
Existing mobile budget apps put recurring billing and forecasting behind subscriptions. okane-plus gives the owner those for free, with multiple currencies and better savings tracking. The owner is the first user; a public release may follow. v1 may be rough, but its data must survive later versions.

## Goals (v1)
- Log money in a few taps: add, amount, category, done.
- Track recurring expenses and incomes, and warn before bill money gets spent.
- Show safe-to-spend and a forecast, per currency.
- Multiple money accounts (cash, bank, e-wallet, savings) in different currencies.

## Non-goals (v1)
Login, backup, any backend, interest calculation or scraping, exchange rates or combined totals, category budgets, push notifications, iOS, web.

## Anti-goals
A feature that needs a paid subscription or a network connection to work. A silently recorded transaction. A wrong balance.

## Stack
- React Native via Expo SDK 58 (RN 0.88) with a development build, TypeScript, Android only.
- `expo-sqlite`, versioned schema migrations from the first release. Reanimated for animation.
- Local tools: JDK 17, compileSdk 37, build-tools 37.0.0, NDK 27.1.
- Jest for calculations, Maestro for on-device flows, React Native DevTools for debugging. No Playwright, as there is no web target.

### Approaches considered
- **Expo development build (chosen):** fast setup and USB live reload; less control over app size.
- **Bare React Native:** more control over size; more setup and upkeep.
- **Web app in a wrapper:** Playwright works directly; not React Native, weaker animation.

## Data
- Money is an integer in the currency's smallest unit plus an ISO 4217 code. No floating point.
- **Account:** name, type, currency (fixed once it has entries), opening balance. Balance = opening balance + its transactions.
- **Transaction:** account, amount, expense or income, category, date, optional note.
- **Transfer:** from account, to account, amount out, amount in (they differ across currencies). Needed for cash withdrawal, exchange and moving money into savings.
- **Recurring item:** expense, income or transfer (such as a regular savings deposit), amount, account(s), category, weekly/monthly/yearly, anchor date. A day that doesn't exist in a month falls back to that month's last day, then returns to the anchor day (31 Jan, 28 Feb, 31 Mar). *(Claude's call)*
- **Occurrence:** each due date is tracked on its own as pending, confirmed or skipped, so two missed months are two overdue items. *(Claude's call)*
- **Categories:** a default set, editable.

## Behaviour
- **Due items:** on the due date the app asks to confirm (amount editable) or skip. Unconfirmed items stay listed as overdue. The next occurrence can also be confirmed early from the recurring screen, so it isn't counted twice. *(Claude's call)*
- **Safe to spend (per currency):** non-savings balances, minus unconfirmed expenses and transfers to savings due from any past date up to and including the next expected income date. With no recurring income, up to the end of the month. Overdue income is not counted.
- **Warnings (in the app):** when an entry or transfer would push safe to spend below zero (it still saves), and when the forecast drops below zero within 90 days.
- **Forecast:** day by day over 3, 6 or 12 months from current balances and recurring items only. It does not estimate everyday spending.
- **Savings:** savings accounts show their balance and history, and are excluded from safe to spend and the forecast balance.

## Screens
Home (safe to spend per currency, due items, warnings), quick add, recurring, forecast, accounts.

Look: modern, curved, generous spacing, restrained translucency, purple gradient palette, smooth gradual animation that respects the system reduce-motion setting. Visual direction is worked out with `impeccable` before the UI is built. Keep RAM use and APK size low.

## Repository rules (first piece of work, issue #1)
Public repo `pth3231/okane-plus`.

- **Flow:** issue, then `feat/<issue>-<slug>` branch from `develop`, then merge into `develop` for testing, then PR from the same feature branch into `main`. Sync `main` back into `develop` after each release merge.
- **`main`:** PR only, no auto-merge. **`develop`:** direct merges allowed. Neither can be deleted or force-pushed. Feature branches are not auto-deleted.
- PRs into `main` include `Closes #<issue>`.
- Issues have task and requirement checklists, updated after every push.
- No AI or agent credit lines in commits, PRs or issues.
- Errors are handled with systematic debugging before any fix.

Files:
- `CONVENTIONS.md`: the rules above, Conventional Commits, clean-code and resource rules (RAM, package size).
- `LICENSE`: PolyForm Noncommercial 1.0.0 with a `Required Notice:` line crediting the owner. Source-available, not OSI open source.
- `AGENTS.md`: project description and agent instructions. `CLAUDE.md` references it.
- Issue and PR templates carrying the checklists and `Closes #`.

## Left to the builder
Code layout, navigation and state libraries (prefer as few dependencies as possible), schema details, component design within the look above.
