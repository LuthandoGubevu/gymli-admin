# Debit orders via Netcash — scope & plan (draft)

Status: **proposal / not started.** Running debit orders is currently *out of scope* in CLAUDE.md §2.
This document scopes adding it as a deliberate new milestone. Nothing is built until it's approved and
the open questions below are answered.

## 1. Goal
Let Gymli **collect recurring membership fees automatically** by debit order through **Netcash**, instead
of only *recording* that a member pays "by debit order". Benefits: recurring revenue, fewer lapsed
members, less front-desk admin, a stronger multi-branch sales story (MetroGym).

## 2. What changes conceptually
Today a payment is logged by hand at reception (any method). With debit orders, Gymli also:
- holds a **mandate** per member (authorisation + bank details, held by Netcash),
- submits a **monthly collection run** to Netcash,
- reads back the **results** and reconciles them into each member's paid period,
- handles **failures** (unpaid / disputed) — which feed straight into gym access.

## 3. Scope

### In (v1)
- Per-member debit-order **mandate** set-up (via Netcash / DebiCheck), stored as a Netcash **token/reference**.
- A **recurring monthly collection** per member on a chosen amount and day.
- A **collection run** (manual "run now" by a manager first; scheduled later) that submits due members to Netcash.
- **Reconciliation**: on success, extend the member's paid period and log an audited payment (method
  "Debit order", `source: netcash`); on failure, flag the member.
- A **debit-order status** per member (active / paused / failed / no mandate) visible to managers.
- **Failure handling**: unpaid/disputed → the member's period is **not** extended → they lock out at the
  gate per the existing access rules; front desk sees why.
- An **audit trail** entry for every submission and result.

### Out (v1 — later or never)
- Automatic retries/dunning sequences (do manually first).
- Salary/creditor payments, invoicing, refunds via Netcash.
- Changing a member's bank details inside Gymli (send them to Netcash's mandate flow instead).
- Multi-currency.

## 4. Architecture impact (the big one)
Gymli today has **no server code** — static web app + Firestore + the check-in PC. Debit orders need a
**secure backend**, because Netcash is called with a **secret service key** that must never touch the
browser, and Netcash sends **result notifications (webhooks)** that something has to receive.

- Add **Firebase Cloud Functions** (needs the **Blaze** plan — already needed for backups). This holds the
  Netcash service key (as a secret, via Functions config / Secret Manager), submits collections, and
  receives Netcash's notify callbacks.
- The web app and Cloud Functions both go through the same Firestore; security rules keep clients out of
  the debit-order internals (only Functions write collection results; managers trigger runs).
- No raw bank account numbers in Firestore — **Netcash holds the mandate**, Gymli stores the **mandate
  reference/token** only.

## 5. Data model (Firestore, draft)
- `members/{id}` — add `debitOrder: { enabled, mandateRef, amountCents, dayOfMonth, status, lastResultAt }`
  (no bank details).
- `debitRuns/{runId}` — a collection run: `branchId`, `period` (e.g. 2027-01), `createdBy`, `status`,
  `counts` (submitted/paid/failed), timestamps.
- `debitItems/{id}` — one line per member in a run: `runId`, `memberId`, `amountCents`, `netcashRef`,
  `result` (pending/paid/unpaid/disputed), `reason`, `settledAt`.
- `members/{id}.periods[]` — on a paid result, add a period exactly like a manual payment, tagged
  `source: 'netcash'` and linked to the `debitItem` (so reports and "paid until" just work).
- `audit` — add-only entries for run submitted, result received, mandate changed.
- Secret: Netcash **service key** in Cloud Functions secrets, **never** in Firestore or the client bundle.

## 6. Flows
1. **Mandate set-up.** Front desk starts it from the member profile → member authorises via Netcash /
   DebiCheck → Netcash returns a mandate reference → stored on the member. (Exact flow depends on which
   Netcash product; confirm.)
2. **Monthly run.** A manager opens "Debit orders", sees who's due, and clicks **Run** (manual in v1).
   A Cloud Function submits the batch to Netcash and writes `debitRun` + `debitItems` (pending).
3. **Results.** Netcash notifies the Cloud Function (webhook) and/or Gymli polls a results endpoint. The
   Function updates each `debitItem`, and on success writes the member's paid period + an audited payment.
4. **Failures.** Unpaid/disputed → member flagged; no period added, so the gate denies them until resolved.
   Front desk sees "debit order failed" on the profile and can take cash instead.

## 7. Access-rule impact
No change to the access *logic* — a successful collection just creates a normal paid period, and a failed
one creates none, so the existing "paid until" / lock-out rules apply unchanged. The shared access
test-vectors are unaffected. (This is a deliberate design choice: debit orders feed the same period model.)

## 8. POPIA & security
- Bank details live with **Netcash**, not Gymli. Store only the mandate reference.
- Netcash service key is a Cloud Functions **secret**; rotate-able; never in the repo, the client, or
  Firestore.
- Webhook endpoint must **verify** the call is really from Netcash (signature / shared secret / IP).
- Every submission and result is audited; no bank numbers in logs or the audit trail.
- Consent for collection is part of the mandate.

## 9. Netcash specifics to confirm (before building)
- Which product: **standard debit orders** vs **DebiCheck** (authenticated — now usually required for new
  mandates; fewer disputes).
- Integration method: **API/web service** vs **batch file upload**, and the **results/notify** mechanism
  (webhook vs polling + the Netcash "Converter"/report files).
- The **service key** and account type, and the **per-transaction fees** (affects your pricing).
- Settlement timing (when money actually lands) so "paid until" dates and reconciliation are correct.
- Mandate set-up UX: hosted by Netcash (preferred) or embedded.
- Sandbox/test credentials for development.

## 10. Milestones
1. **Spike + confirm** — get a Netcash test account, read their integration docs, confirm product and API.
   (Mostly your side + a short technical spike.)
2. **Backend foundation** — Firebase Functions on Blaze, secret storage, a hello-world Netcash call in sandbox.
3. **Mandates** — store/show a member's mandate + status; start the Netcash mandate flow.
4. **Collection run (manual)** — "who's due", submit a run, write items, reconcile results into periods.
5. **Failures & status UI** — flagging, front-desk view, manager "Debit orders" page + report.
6. **Harden** — webhook verification, retries policy, audit, POPIA review; then scheduled (automatic) runs.

## 11. Risks / open questions
- Scope creep into full billing — keep v1 tight (collect + reconcile only).
- Disputes/chargebacks and the admin around them (DebiCheck reduces this).
- Settlement delay vs when access should extend — decide whether a period extends on **submission** or on
  **confirmed settlement** (recommend: on confirmed paid).
- Pricing: Netcash per-transaction cost vs your flat fee.
- Adds a backend to a currently server-less product — more to maintain and secure.

## 12. Testing
- Unit tests for due-selection, reconciliation (paid/unpaid/disputed → period or none), and amount/date math.
- Firestore rules tests: clients can't write `debitItems`/results; only Functions can; managers can trigger runs.
- A sandbox end-to-end run against Netcash test credentials before go-live.
