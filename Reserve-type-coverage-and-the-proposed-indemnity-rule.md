# Reserve type coverage and the proposed indemnity rule

This note answers three questions in one place.

1. How much of the staging reserve data would get a reserve type with the new lookup types, codes and mapping?
2. What indemnity rule are we proposing, and how solid is it?
3. How would all reserve rows be transformed and loaded from source to CXP with that mapping?

Each statement is marked as Fact, Hypothesis or Open question.

Short meanings, for readers new to the topic:
- A reserve is money set aside for a claim that is still open.
- A reserve type is one coverage plus one category, for example CULPHYS and Physical Damage.
- Indemnity is the money paid for the loss itself, such as repairs or injury costs.
- Expense is the cost of handling the claim, such as adjuster or legal fees.
- A claimant and product group is one claimant under one product code. Some counts below use this group.

---

## 1. The answer in one view

About 80% of staging reserve rows (336,123 of 419,635) would get a reserve type. About 20% would not, so that part is a hard gap and not a guess.

Only 27.9% is settled. The 52.2% slice depends on a rule that the business has not approved yet.

```mermaid
pie showData title Staging reserve rows by mapping outcome (419,635 rows)
    "Indemnity, one type only" : 46569
    "Expense, type exists" : 70384
    "Indemnity, needs proposed rule" : 219170
    "Indemnity, no type in CXP" : 83486
    "No valid target product" : 26
```

| Outcome | Rows | Share | Kind |
|---|---:|---:|---|
| Indemnity, one type only | 46,569 | 11.1% | Fact |
| Expense, type exists | 70,384 | 16.8% | Fact, with one caveat (see below) |
| Indemnity, needs proposed rule | 219,170 | 52.2% | Hypothesis |
| Indemnity, no type in CXP | 83,486 | 19.9% | Open question |
| No valid target product | 26 | 0.01% | Open question |
| Total staging reserve rows | 419,635 | 100% | |

How to read the table:
- Settled today: the first two lines, 27.9% together (116,953 rows).
- Gets a type only if the rule is approved: 52.2%.
- Cannot load until the setup changes: 19.9% plus 0.01%.

Caveat on the expense line (Fact for the type existing, Hypothesis for the category). Every approved coverage has all six expense categories, so each expense row can get a type. But the current mapping rule sends every expense row to Admin. The staging expense code has three values: ADMN (65,040 rows), IA (3,881) and LEG (1,473). If each code should go to its own category, that is a hypothesis. In the data, only LEG has clear support: 94% of LEG groups have an attorney fee payment, while IA lines up only weakly with adjuster expense.

---

## 2. The proposed indemnity rule

This is what we would put to the business. The flow chart covers the 349,241 indemnity rows (83% of all rows). Expense rows are not in it.

```mermaid
flowchart TD
    A["Indemnity reserve row<br/>349,241 rows, 83% of all"] --> B{"Valid target coverage?"}
    B -- No --> H1["Hold, no target<br/>TRKPA, BADPRODUCT<br/>16 rows"]
    B -- Yes --> C{"Indemnity types in<br/>target coverage?"}
    C -- "0" --> H2["Hold, no type<br/>TRKPL, TRKUL, TRKGL<br/>83,486 rows, 19.9%"]
    C -- "1" --> U["Use the one type<br/>13 product codes<br/>46,569 rows, 11.1%"]
    C -- "2 or more" --> R["Proposed rule, chosen by product code<br/>219,170 rows, 52.2%"]
    R --> R1["TRKPD<br/>Physical Damage 1085<br/>205,385 rows, 48.9%"]
    R --> R2["TRKDT<br/>Downtime 1103<br/>495 rows, 0.1%"]
    R --> R3["7 BI or PD codes<br/>Injured claimant or BI loss type?<br/>Yes: Bodily Injury<br/>No: Property Damage<br/>7,607 rows, 1.8%"]
    R --> R4["TRKPIP<br/>PIP Insd 1092<br/>5,683 rows, 1.4%"]
```

### Steps

1. If the product code has no valid target coverage, hold the row. This is 16 rows (Open question).
2. Count the indemnity types the target coverage has in CXP.
   - 0 types: hold the row. This is 83,486 rows (Open question). Lookup values may only be added through CXP configuration, so the load must not add them.
   - 1 type: use it. This is 46,569 rows (Fact). The 13 product codes are TRKRB, TRKMTC, TRKSTCPD, TRKSTCMTC, TRKSTCTI, TRKTI, TRKRR, TRKTPP, TRKLDG, TRKLD, TRKOBEL, TRKMP and TRKETE.
   - 2 or more types: choose by product code, as in the next table. This is 219,170 rows (Hypothesis).

### The four choices for coverages with several types (Hypothesis)

| Product code | Proposed choice | What the data says | What the business must confirm |
|---|---|---|---|
| TRKPD (205,385 rows) | Physical Damage 1085 on every row | The source has its own Downtime products (TRKDT and TRKSDT). Only 71 of 58,596 claimant groups have a downtime payment, and none has a rental payment. | That TRKPD is always the physical loss and never downtime. |
| TRKDT (495 rows) | Downtime 1103 on every row | The source product is Downtime. | Nothing more. This one is easy. |
| TRKBL, TRKUMU, TRKUIM, TRKUM, TRKNTL, TRKTBL, TRKTNTL (7,607 rows) | Bodily Injury if the claimant is marked injured or the claim loss type is BI. Otherwise Property Damage. | Only 154 of 7,607 rows have an injured claimant. The claimant type is O on every claimant, and claim type and cause of loss carry no usable value. | How to tell injury from property damage when the data cannot. |
| TRKPIP (5,683 rows) | PIP Insd 1092 on every row | 213 of 804 groups have a medical payment, which does not separate the three PIP types. No field points to Loss Transfer (1098). OBEL (1122) already has its own product code. | That Insd is the right default. |

---

## 3. How to transform and load all reserve rows

This is the proposed order of work for every reserve row, indemnity and expense. It uses the mapping and the indemnity rule from the sections above. The parts marked Hypothesis or Open question stay open until the business answers.

```mermaid
sequenceDiagram
    autonumber
    participant S as Source reserve table
    participant G as Staging current rows
    participant L as Load step
    participant M as Mapping and crosswalk
    participant T as CXP ReserveType table
    participant R as CXP Reserve table
    participant X as Exception list

    S->>G: Copy reserve rows and keep the current version of each
    Note over G: 419,635 current rows. Indemnity 349,241 and expense 70,394
    L->>G: Read each current reserve row
    L->>M: Find the target coverage from the product code
    alt No valid target, BADPRODUCT or TRKPA
        L->>X: Hold the row, reason is no target, 26 rows
    else Valid target
        alt Row is expense, 70,384 rows
            L->>M: Find the category from the expense code
            Note over M: ADMN is Admin, IA is Independent Adjuster Cost, LEG is Legal Expense. Hypothesis
            M-->>L: Coverage and category
        else Row is indemnity
            L->>M: Count the indemnity types of the coverage
            alt 0 types, TRKPL or TRKUL or TRKGL
                L->>X: Hold the row, reason is no indemnity type, 83,486 rows
            else 1 type
                M-->>L: Use the one type, 46,569 rows
            else 2 or more types
                M-->>L: Apply the product rule, 219,170 rows. Hypothesis
            end
        end
        opt Coverage and category were resolved
            L->>T: Look up the ReserveTypeID
            Note over T: Read only. The load never adds or changes lookup rows
            alt ID found and active
                L->>R: Write one adjustment row with the type, amount, date and claim keys
                Note over R: Child types only. Parent types 1000, 2000 and 3000 are never loaded
            else ID missing
                L->>X: Hold the row, reason is lookup value missing
            end
        end
    end
    Note over L,R: Open question, negative adjustments. Skip those that equal a payment, or load them as reductions
    L->>L: Reconcile counts
    Note over L,X: Staging rows must equal loaded rows plus held rows
```

### What each step does

1. Copy and keep current (Fact). The source reserve table is copied to staging, and only the current version of each row is kept. The staging load key leaves out the transaction date, the expense amount and the expense type, so rows collapse: 618,893 raw rows become 419,635 staging rows. This is why counts here are staging counts.
2. Find the target coverage (Fact). The product code goes through the source to coverage mapping. 27 of the 28 product codes have a target. BADPRODUCT has none, and TRKPA has a target that does not fit its description.
3. Split by row type (Fact). Every staging reserve row is either indemnity only (349,241 rows) or expense only (70,394 rows). None has both, so each row follows one path.
4. Expense path (Fact for the type existing, Hypothesis for the category). Every approved coverage has all six expense categories. The category comes from the expense code. The current mapping rule sends every expense row to Admin, so IA and LEG rows would land on Admin until the category rule is approved.
5. Indemnity path (Hypothesis). Zero types go to the exception list, one type is used as is, and two or more types use the product rule from section 2.
6. Look up the ReserveTypeID (Fact). The ID is read from the CXP reserve type table by coverage and category. The table has 727 rows, all active. If a value is missing, the row is held and raised as a question. The load must never insert, update or delete lookup rows.
7. Write the reserve row (Hypothesis). The CXP reserve table is an adjustment ledger, so each source row becomes one adjustment row. The reserve for a claimant and type is the sum of approved rows. Load on child types only. Whether source adjustments record the outstanding reserve is still a hypothesis, and 44% of groups on closed claims do not net to zero.
8. Reconcile (Fact). Every staging row must end up loaded or held. Nothing is dropped without a reason.

### Expected result if the hypotheses are accepted

| Result | Rows | Share |
|---|---:|---:|
| Loaded, expense | 70,384 | 16.8% |
| Loaded, indemnity with one type | 46,569 | 11.1% |
| Loaded, indemnity by the product rule | 219,170 | 52.2% |
| Held, no indemnity type | 83,486 | 19.9% |
| Held, no valid target | 26 | 0.01% |
| Total staging rows | 419,635 | 100% |

Loaded is 336,123 rows (80.1%) and held is 83,512 rows (19.9%). If the business rejects the product rule, the 219,170 rows move from loaded to held.

### What still blocks a full load

- No indemnity type for RRGPRIM, RRGULD and RRLGENL, so 83,486 rows stay held (Open question).
- The injury split for the BI and PD coverages, and the default for uninsured and underinsured motorist rows (Open question).
- The category rule for ADMN, IA and LEG expense rows (Hypothesis).
- How to treat negative adjustments (Open question).
- The product code with no target, and the 12,630 reserve groups that have no ClaimProduct row, which need a decision on where their coverage comes from (Open question).

---

## 4. How shaky the rule is

- Mostly low risk, but still a hypothesis: TRKPD makes up 48.9 of the 52.2 points. The evidence points one way.
- Small by rows, high risk: the other three choices cover only 13,785 rows (3.3% of all rows). They are the weak part, because the source gives no real signal for the injury split. About 98% of the BI and PD rows would fall to Property Damage by default.
- Counts are rows, not dollars. A small group of rows can still carry a large amount, so the business should also see the amounts for the weak choices.

## 5. Open questions for the business

1. Should uninsured and underinsured motorist rows (TRKUMU, TRKUIM, TRKUM, 1,111 rows) default to Bodily Injury? The source gives no signal, so this is a business call. It also ties to the master category list, which has categories for these coverages that no reserve type uses yet.
2. Where should indemnity money go for TRKPL, TRKUL and TRKGL? Their target coverages (RRGPRIM, RRGULD and RRLGENL) have no indemnity reserve type. These rows are 24% of all indemnity rows. Until CXP has a type, or another coverage is named, they sit in an exception list.
3. What should happen to TRKPA and BADPRODUCT? TRKPA is described in the source as Passenger Accident Plan I, and CXP has no such coverage, so the CULPHYS target does not fit. BADPRODUCT is not a real product.

---

## 6. Notes on the numbers

- All counts are staging rows. Staging holds 419,635 current reserve rows and the raw table holds 618,893. The staging load key leaves out the transaction date, the expense amount and the expense type, so rows collapse. The raw table was not run through this mapping, but earlier checks showed the raw and staging splits are almost the same.
- Shares are shares of all 419,635 rows, counted by row and not by amount.
- The numbers come from the Source to coverage and Indemnity rule tabs of the crosswalk workbook. The data behind each hypothesis and open question is on its Evidence tab.
- The proposed rule is a hypothesis. It is not a decision and not a validated mapping.
