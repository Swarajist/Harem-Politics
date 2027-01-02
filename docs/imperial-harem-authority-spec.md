# Harem Politics: Sovereign Imperial Harem Authority, Ranked Consorts & Coalitions (spec)

Status: master design spec (planning stage — **not yet implemented**). Last updated 2027-01-01.
Numbers marked *(tune)* are starting values to verify in play. "She" stands for the scripted harem-sex pronoun throughout.

---

## 0. Scope, Principles & Sovereign vs. Subject Split

### Where it applies

This system governs **Sovereign Four Consorts courts** (`can_have_four_consorts_trigger = yes`, which already requires `hp_is_sovereign_trigger = yes`, `highest_held_title_tier >= tier_empire`, a settled harem, and the `can_appoint_four_consorts` cultural parameter) whenever **either**:

1. The ruler is a **player**, **OR**
2. The ruler is an **AI Sovereign Four Consorts ruler** who has at least one living consort who is a **player's close family member or house member** (`hp_imperial_authority_active_trigger` using `any_player`).

- **Why targeted AI activation is efficient:** Only 0–2 AI sovereigns on the entire map ever qualify (typically just the Chinese Emperor when the player is a Tang/Song vassal or minister). The AI Emperor already runs yearly abstract favor scoring (`hp_favor_ai_score_harem_effect`), so Authority & Coalitions run on his harem **without** needing the player Favor Pot, Household Spending, or hidden player task UI.
- **Automatic cleanup:** Once no player kinswoman remains in the AI Emperor's harem (death, divorce, or player character switch), his Authority & Coalition variables are cleared so zero stale data lingers in the save.

| Court Type | Authority System | Harem Keeper Role |
| :--- | :--- | :--- |
| **Sovereign Imperial China** (and other sovereign Four Consorts realms) | **Main Authority, Consort Authority & Coalitions** (this spec) | Pure administrative palace eunuch / female official: manages **Household Spending** and Keeper duties. No Head vs. Keeper meter. |
| **Chinese & Japanese Subjects** (non-sovereign governors, dukes, kings) | Existing **Head vs. Harem Keeper** authority system | Rival seat competing against the Head on the 100-point bar. |
| **Sovereign Japan** *(future)* | Dedicated Ceremonial Regent / House Bloc variant *(Pillar 4 hooks stay compatible)* | Administrative palace official. |

### Role of the Harem Keeper in Sovereign China

- The Head vs. Keeper authority meter remains **deactivated** (`can_have_four_consorts_trigger = no` in `calyver_harem_authority_active_trigger`).
- `hp_harem_keeper_court_position` remains **active** as an administrative official running **Household Spending** (`None` to `Lavish`) and the three Keeper duties (*Whisper Network*, *Order the Chambers*, *Guard the Household*).
- Keeper duty strength (`hp_keeper_task_authority_value` in `common/script_values/hp_officer_task_values.txt`) scales off the Keeper's **own Court Position Aptitude** (`0–100`) rather than harem authority.
- Officers (Keeper, Chief Eunuch, Lady-in-Waiting, Warden, Midwife) can still **back** a consort inside a Harem Coalition (Section 3), without ever leading a coalition or claiming Main Authority themselves.

### Core Design Principles

1. **Legal rank vs. real power.** The Empress never automatically loses her Empress title or ritual precedence when out-authorized — *"the Empress is the Empress"* until formally deposed or demoted — while operational control of the Six Palaces (**Main Authority**) follows whoever commands the Inner Court.
2. **Ranked Consorts matter everywhere.** The Four Consorts and Nine Imperial Concubines plug directly into the Favor Pot, Harem Splendor, Neglect rules, Harem Plots, and Authority.
3. **Zero dilution from large harems.** Unranked, unfavored, childless, lowborn background concubines contribute `0` base authority clout, so a 40-concubine harem never artificially dilutes major contenders below task thresholds.
4. **Inner Court & Outer Court connect with full DLC parity.** Chinese Dynastic Cycle Movements (`situation:dynastic_cycle`) and `waiqi` family offices feed into Pillar 4, with a **100% cap-equivalent fallback** for players without the *All Under Heaven* DLC.
5. **Coalitions layer cleanly on top of Individual Authority.** Individual Authority works standalone even with 0 coalitions; Coalitions pool allies' authority (`Leader's Own + 50% of Allies`) without letting a mob of weak concubines topple a strong Empress.

### How the pieces fit together

```
 [Ranked Consorts & Kin] ──> Favor Pot (claims, Splendor, upkeep, no physical neglect)
          │
          ▼
 [5 Pillars of Raw Clout] ──> Normalized Personal Authority % (sum = 100%, 0% dilution from nobodies)
   • Rank (0–35)
   • Favor (0–30)
   • Imperial Issue (0–25)
   • Outer Court: Family Office (0–14) + Movement Champion / Fallback (0–8 / 0–6) [cap 20]
   • Personal Acumen (0–15)
          │
          ▼
 [Coalitions (min 3 members, ≤75% of harem)] ──> Effective Authority %
   • Strongest member = automatic Leader           = Leader's Own % + 0.5 × Σ Allies' %
   • Officers add flat +2–4% outside denominator     + Officer Bonus (+2–4% each) + optional Ruler Support (8–10%)
   • Types: Power-Hungry / Defensive / Traditionalist
          │
          ▼
 [Main Authority (highest Effective %)] ──> Renames hp_harem_head_court_position
   • Empress retains legal title & +6 rank claim   • Tasks gated by % (35 / 45 / 60)
   • #1 non-backer Opponent shown on right of bar  • Eclipsed Empress → plots & deposition pressure
          │
          ▼
 [Outer Court Feedback (Waiqi & Throne Debts)]
   • Prestige / Influence / Movement Power / Shield for kinswomen's houses
   • Kingmaker Throne Debt hooks (1–2 weak hooks, delayed until Ascension, non-pro_hegemon only)
```

---

## 1. Integrating Ranked Consorts Into Existing Overhaul Systems

Before layering the new Authority and Coalition systems on top, Ranked Consorts must be properly wired into the existing favor-overhaul systems.

### 1.1 Favor Pot Rank Claims (`hp_claim_pts_rank` & `hp_why_rank_for`)

The Imperial rank precedence is **`Primary Spouse (Empress) > High Consorts (Grand > Pure > Virtuous > Worthy) > Imperial Concubines > Secondary Spouses > Regular Concubines`**. Even though "Imperial Concubine" carries *concubine* in the name, they are ranked consorts who outrank ordinary secondary spouses inside Four Consorts courts and act as the equivalent of Secondary Spouses in other realms.

Update `hp_claim_pts_rank` (`common/script_values/hp_favor_source_values.txt`) so court-position ranks grant proper monthly claim points (AI yearly scoring in `hp_favor_ai_score_harem_effect` inherits `hp_claim_points` automatically):

| Consort Rank | Trigger / Position | Claim Points *(tune)* |
| :--- | :--- | :---: |
| **Empress (Primary Spouse)** | `scope:harem_liege.primary_spouse ?= this` | **+6** *(unchanged)* |
| **Grand Consort (*Guifei*)** | `has_court_position = grand_consort_court_position` | **+5** |
| **Pure / Virtuous / Worthy Consorts** | `pure_` / `virtuous_` / `worthy_consort_court_position` | **+4** |
| **Imperial Concubine** *(Nine Concubines)* | `has_court_position = imperial_concubine_court_position` | **+3** *(same as Secondary Spouse; **+4** if also `hp_concubine_elevated` — tune)* |
| **Secondary Spouse** *(polygamy)* | `is_spouse_of = scope:harem_liege` | **+3** *(unchanged)* |
| **Elevated Concubine** *(regular mother)* | `has_trait = hp_concubine_elevated` | **+2** *(unchanged)* |
| **Unranked Concubine** | — | **0** |

Add matching green bullets to `hp_why_rank_for` (`common/customizable_localization/hp_favor_reasons_customizable_localization.txt`): *Grand Consort*, *High Consort*, and *Imperial Concubine*.

### 1.2 Harem Splendor & Pot Supply Parity (`calyver_favor_pool_values.txt`)

- **Splendor Quality (`calyver_harem_splendor_consort_quality`)**: Add **`+6`** for Grand Consort, **`+4`** for Pure / Virtuous / Worthy Consorts, and **`+2`** for Imperial Concubines so filling the ranked Inner Court helps a Hegemon meet their `1000+` Expected Splendor.
  - *Optional birth scaling*: Replace flat `+4` for `is_lowborn = no` with a natal family rank scale (Baron/Count `+2`, Duke `+4`, King `+6`, Emperor `+8`).
- **Pot Supply Parity (`hp_fav_spending_pot_value`)**: Count **High Consorts** (Grand / Pure / Virtuous / Worthy) at the **`0.30` spouse upkeep weight** instead of `0.15` concubine, preventing four High Consorts demanding `+4/+5` claim points from starving the pot.

### 1.3 Neglect Immunity & Harem Plots

- **Physical Neglect Immunity (`hp_neglect_update_effect`)**: Ranked Consorts (Four Consorts and Nine Imperial Concubines) hold guaranteed palace stipends and are **immune to physical neglect modifiers** (*Underfed*, *Malnourished*, *Threadbare*, etc.) while holding their rank. When Unfavored, their danger is **political eclipse and demotion**, not starvation. (Unranked and demoted / Side Chambers concubines keep full neglect rules.)
- **Harem Plots (`hp_harem_plot_*`)**:
  - High Consorts are always valid targets in `hp_plot_mother_target_trigger` even when not Favored (ambitious Imperial Concubines have reason to discredit a High Consort and open a seat).
  - Ambitious Imperial Concubines and High Consorts receive a plot-start bonus when they **out-favor a higher-ranked rival**.

### 1.4 Retiring Grand Consort Tasks (`calyver_grand_consort_tasks.txt`)

- **Remove standalone Grand Consort court-position tasks** because:
  1. They duplicate and overlap with the Harem Keeper's and Main Authority's duties (*Balance Favor* ↔ *Order the Chambers*, *Encourage Relationships* ↔ *Keep the Peace*).
  2. Giving tasks solely to the Grand Consort while *Pure*, *Virtuous*, and *Worthy* Consorts have none is asymmetrical — if High Consorts ever gain unique duties in the future, all four should have them.
- **Flag migration:** Existing event and interaction checks for `gc_balancing_favor_flag` and `gc_promoting_harmony` should be redirected to the Keeper's *Order the Chambers* and Main Authority's *Keep the Peace* duties respectively.

---

## 2. Individual Authority: The 5 Pillars of Raw Clout

Calculated **monthly** (and whenever the Harem window refreshes) and stored on each participant. Normalization keeps the Inner Court summing to `100%`:

$$\text{Personal Authority \%}_i = \frac{\text{Raw Clout}_i}{\sum_j \text{Raw Clout}_j} \times 100$$

### 2.1 Participants

| Role | Contends for Main Authority? | Can Lead a Coalition? | Notes |
| :--- | :---: | :---: | :--- |
| **Empress (Primary Spouse)** | Yes | Yes | Retains ritual title & `+6` favor claim even if eclipsed. |
| **Active Empress Dowager** | Yes | Yes | See activation rule below. |
| **Four Consorts** | Yes | Yes | Always generate base rank clout (`> 0%`). |
| **Nine Imperial Concubines** | Yes | Yes | Always generate base rank clout (`> 0%`). |
| **Unranked Consorts / Grown Kin** | Only if clout `> 0` | Only if clout `> 0` | Background nobodies stay at `0` clout (anti-dilution). |
| **Palace Officers** *(Keeper, Chief Eunuch, Lady-in-Waiting, Warden, Midwife)* | **No** | **No** | Backers only. Kept **out** of the 100% Personal Authority denominator; each aligned officer adds a flat **`+2%` to `+4%`** Effective Authority bonus to the leader they back (preventing 5 officers from diluting consorts' `%`). |

### 2.2 Empress Dowager Activation Rule

Some Empress Dowagers stepped back into quiet devotion; others (Lü Zhi, Dou, Wu, Cixi) dominated the court. The ruler's mother (or grandmother, if holding Dowager status) enters the Authority pool as an **Active Empress Dowager** when **any** of the following holds:

1. **Young or newly enthroned sovereign**: ruler under age `25` *(tune)*, currently in a regency, or former regent.
2. **Vacant Empress seat**: no Primary Spouse currently holds the Empress position.
3. **Political drive or strong backing**: she holds `ambitious`, `arrogant`, `schemer`, or `diligent`, **or** commands strong `waiqi` family backing.

Otherwise, a `content`, `humble`, or `zealous` Dowager **retires to quiet devotion** once an Empress is established — keeping her high `Kept` comfort bar without contesting palace authority. An active Dowager does *not* automatically oppose the Empress: if they are friends, kin, or share a Movement/Coalition, she can back the Empress instead.

### 2.3 The 5 Pillars of Raw Clout

#### Pillar 1 — Formal Rank (`0–35` pts) *(tune)*

| Standing | Points |
| :--- | :---: |
| **Empress (Primary Spouse)** | **35** |
| **Active Empress Dowager** | **30** *(**35** if former Regent)* |
| **Grand Consort (*Guifei*)** | **22** |
| **Pure / Virtuous / Worthy Consorts** | **16** |
| **Imperial Concubine** *(Nine Concubines)* | **8** |
| **Secondary Spouse** *(polygamy)* | **6** |
| **Elevated Concubine** *(mother)* | **4** |
| **Unranked Concubine** | **0** *(anti-dilution rule)* |

*Officer note:* Palace Officers (`Keeper`, `Chief Eunuch`, `Lady-in-Waiting`, `Warden`, `Midwife`) are **not** included in Pillar 1 or the 100% Personal Authority denominator (so 5 competent officers cannot add ~50 phantom clout and push everyone below `45%` / `60%`). Instead, each aligned officer grants a **flat `+2%` to `+4%` Effective Authority bonus** *(tune, by aptitude/office)* directly to whichever Coalition Leader they back (Section 3.5).

*Precedence note:* Pillar 1 follows `PS (35) > Grand Consort (22) > Other High Consorts (16) > Imperial Concubine (8) > Secondary Spouse (6) > Elevated Concubine (4) > Unranked (0)`.

#### Pillar 2 — Sovereign's Favor (`0–30` pts) *(tune)*

Only counts from **Neutral (`290`) upward** so Unfavored/Forgotten consorts add `0` dilution:

| Favor Tier | Range | Points |
| :--- | :---: | :---: |
| **Forgotten / Unfavored** | `0–289` | **0** |
| **Neutral** | `290–674` | **2–10** *(scaled)* |
| **Favored** | `675–867` | **15–22** *(scaled)* |
| **Beloved** | `868–964` | **25–30** *(scaled)* |

*Empress Dowager exception:* uses the Emperor's filial opinion + her `Kept` tier (**`0–20` pts**).

#### Pillar 3 — Imperial Issue (`0–25` pts, capped) *(tune)*

- Mother (or legal adoptive mother via custom relation `hp_adoptive_mother`, Section 7.1) of the **Primary Heir / Crown Prince**: **`+18`**
- Each other **eligible inheriting Prince**: **`+5`**
- Each **Princess**: **`+2`**
- **Visibly pregnant** (`pregnancy_days >= 90`): **`+4`**

*(A childless Empress gets `0` here and is genuinely vulnerable to a prolific rival; an Empress with the Crown Prince stands at `35 + 18 = 53` before anything else.)*

#### Pillar 4 — Outer-Court Backing: `Waiqi` & Political Movements (`0–20` pts, capped) *(tune)*

Split into **Part A** (universal direct family office) and **Part B** (DLC Movement Champion *or* cap-equivalent non-DLC fallback). Both paths share the **exact same `20`-point ceiling**.

**Part A — Direct Family Rank & Office (`0–14` pts, applies to every consort, with or without DLC)**

Takes the **highest** office/rank held by a living close family member (parents, siblings, grandparents; half-weight if only a distant House Head):

| Family Office / Rank | Vanilla / CK3 Hooks | Points |
| :--- | :--- | :---: |
| **Grand Chancellor / Diarch / Regent / Liege-or-Above / Dominant Family Head** | `title:e_minister_chancellor`, `is_diarch_of_target = top_liege` (*Grand Secretariat*, Ceremonial Regent, Vizier), `is_liege_or_above_of`, or head of a **Dominant Family** (administrative / celestial / imperial dominant family) | **+14** |
| **Imperial Minister / Favored Minister / Councillor / Allied King-Emperor / Dominant Family Member** | `title:e_minister_*` (Six Ministries), `favored_minister_court_position`, `is_councillor_of`, allied King+, or non-head member of a **Dominant Family** | **+10** |
| **King-tier Circuit Governor / Powerful Vassal** | `tier_kingdom+` vassal governor or `is_powerful_vassal_of` | **+7** |
| **Duke-tier Governor** | `tier_duchy` vassal governor | **+4** |
| **Minor Official / Noble Estate Baseline** | `is_lowborn = no` | **+2** |
| **Lowborn** | `is_lowborn = yes` | **0** |

*Result:* The Grand Chancellor's daughter **always** receives `+14` from her father's office, even when he is not a movement leader and his movement is out of power.

**Part B — Movement Champion (`0–8` pts with *All Under Heaven* `situation:dynastic_cycle`) vs. Non-DLC Fallback (`0–6` pts)**

- **When `exists = situation:dynastic_cycle` (*All Under Heaven* active):**
  - Each of the 4 Dynastic Cycle Movements (`conservative_movement`, `advancement_movement`, `expansion_movement`, `pro_hegemon_movement`) supports **at most ONE `#1 Inner-Court Champion`**. Two consorts from the same movement never duplicate the bonus — non-champions get `0` from Part B and stand strictly on Part A.

| Movement | Eligibility | How `#1 Champion` Is Picked | Historical Parallel |
| :--- | :--- | :--- | :--- |
| **`conservative_movement`** | Close family / House Head in movement, **or** allied/friendly with `var:movement_leader` | Highest `Harem Rank + Part A Family Office` | Zhangsun Wuji & Guanzhong aristocrats backing Empress Wang |
| **`advancement_movement`** | Same as above | Highest `Harem Rank + Part A Family Office` | Scholar-official clans backing a literary consort |
| **`expansion_movement`** | Same as above | Highest `Harem Rank + Part A Family Office` | Frontier generals backing a martial lineage |
| **`pro_hegemon_movement`** | **No family tie required.** Any consort at **Favored (`675+`) or Beloved (`868+`)** not already another movement's `#1 Champion` *(falls back to family/rank rule only if nobody is Favored/Beloved)* | Highest `var:favor` | Li Yifu & Xu Jingzong rallying behind Wu Zetian |

  - *Incumbent stickiness:* An existing Movement `#1 Champion` receives a **`+2` stickiness bonus** *(tune)* when comparing `Harem Rank + Part A Family Office` so the Champion banner does not flicker between two ministers' daughters over a 1-point shift.
  - `#1 Champion` bonus points:
    - Base Champion of an active Movement: **`+3`**
    - Movement is currently in power (`exists = var:movement_favored`): **`+3`**
    - Close kin or house ally is `var:movement_leader`: **`+2`**
  - *Same-movement example:* If `conservative_movement` is favored, **Empress Wang** (ally of its leader) takes `+14 (Part A) + 8 (Part B) → 20 capped`; **Noble Consort Liu** (daughter of the Minister of War in the *same* movement) gets `+10 (Part A) + 0 (Part B) = 10` and naturally aligns with Wang — or inherits the `+8` Champion banner if Wang falls.

  - *Movement eligibility note:* Ties to a **Regent / Diarch**, **Dominant Family**, or **liege-or-above** of the harem liege also qualify as outer-court backing when evaluating Movement `#1 Champion` eligibility (and in the non-DLC fallback below).

- **When `situation:dynastic_cycle` does NOT exist (No-DLC or outside China):**
  - `0–6` pts from **Dynasty Renown** + whether her House Head is the `#1` most powerful vassal / **Dominant Family** / **Regent** / **liege-or-above** in the realm — reaching the **exact same `20`-point Pillar 4 cap**.

#### Pillar 5 — Personal Acumen (`0–15` pts) *(tune)*

- **`(Diplomacy + Intrigue) × 0.3`** (max `12`)
- Personality adjustment: **`+3`** for `ambitious`, `schemer`, or `diligent`; **`-3`** for `shy`, `craven`, or `content` (clamped `0–15`).
- *Anti-dilution rule:* **`0`** for unranked concubines unless they have at least **Neutral+ Favor (`290+`)**, a living imperial child, or Coalition membership.

### 2.4 Worked Sanity Check (Empress Wang vs. Consort Xiao vs. Consort Liu vs. Wu Zetian)

Imagine a 20-woman Tang harem where 15 unranked concubines have `0` clout:

| Character | Rank | Favor | Issue | Outer Court | Acumen | Raw Clout | Personal % |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Empress Wang** *(childless, Wang/Zhangsun bloc)* | 35 | 3 | 0 | 20 *(14+8 cap)* | 6 | **64** | **~29%** |
| **Pure Consort Xiao** *(Beloved, 1 prince)* | 16 | 27 | 5 | 6 | 6 | **60** | **~27%** |
| **Noble Consort Liu** *(Favored, minister's daughter)* | 22 | 16 | 2 | 10 *(same mov.)* | 8 | **58** | **~26%** |
| **Imperial Concubines** *(combined; officers add flat `+2%–4%` outside the denominator)* | — | — | — | — | — | **~28** | **~13%** |
| **15 Background Unranked Concubines** | 0 | 0 | 0 | 0 | 0 | **0** | **0%** |

*(Exact percentages rescale automatically to 100% — keeping officers out of the denominator raises each consort's Personal % cleanly by ~3–5 points compared to a diluted pool.)*

---

## 3. Harem Coalitions & Effective Authority

### 3.1 Multi-Coalition Architecture (Leader-Centric Storage)

Multiple coalitions of the **same type** are allowed (e.g., **two rival Power-Hungry coalitions** + one Defensive + one Traditionalist), capped at **4–5 active coalitions total**.

Rather than naming lists after coalition types, attach each coalition directly to its **Leader character** for fast `O(N)` monthly updates and trivial type flips:

| Scope | Variable / List | Purpose |
| :--- | :--- | :--- |
| **Ruler** | `variable_list = hp_coalition_leaders` | All active coalition leaders (max 4–5). |
| **Coalition Leader** | `var:hp_coalition_type` | `flag:power_hungry`, `flag:defensive`, or `flag:traditionalist`. |
| **Coalition Leader** | `variable_list = hp_coalition_members` | Every member in this coalition (including officers). |
| **Coalition Leader** | `var:hp_coalition_authority` | Cached Effective Authority % of this coalition. |
| **Coalition Leader** | `var:hp_def_grievances` | Defensive-only counter tracking unpunished attacks on members. |
| **Coalition Leader** | `var:hp_def_linger` | Defensive-only grace timer (`days = 180–365`, e.g. `270`) keeping a Defensive coalition alive after its Power-Hungry threat falls. |
| **Member** | `var:hp_my_coalition_leader` | Back-pointer to her current coalition's leader (unset if independent/undecided). |
| **Member** | `hp_coalition_switch_cooldown` | Character flag (`days = 180–365`) preventing ping-ponging between coalitions (bypassed if her leader dies, leaves court, or coalition dissolves). |

- **Size & Cap Rules:**
  - Minimum **3 members** to activate a formal Coalition (2 aligned people remain an informal pair lending support, without formal Coalition bonuses or plot coordination).
  - At most **75%** of eligible harem adults and officers may belong to coalitions (**≥ 25% remain undecided**).
  - Palace officers (Harem Keeper, Chief Eunuch, Lady-in-Waiting, Warden, Midwife) may join as **backers** (contributing flat `+2%–4%` Effective Authority outside the 100% Personal % denominator).

### 3.2 How Backing Works (Coalitions vs. Informal Pairs vs. Undecided)

Coalition members **are** a leader's backers — truly Undecided members back nobody, keeping the `75%` cap meaningful:

| Group | Counts as a Backer? | What They Do |
| :--- | :---: | :--- |
| **Coalition Members (3+)** | **Yes** | Lend `50%` of Personal % (or flat `+2%–4%` if an officer) to their Leader, appear as backers in the UI, and unlock Coalition perks & coordinated Harem Plots. |
| **Informal Pair (2 people: Leader + 1 Ally)** | **Yes (authority only)** | Ally still lends `50%` of Personal % (and is not mislabeled as the Leader's rival on the top bar), without formal Coalition perks/schemes until a 3rd member joins. |
| **Independent Contenders** | **No** | Stand on their own Personal % alone — eligible as `#1 Opponent` on the top bar. |
| **Undecided Pool (≥ 25% of harem)** | **No** | Fence-sitters who back nobody — the swing pool coalitions compete to win over. |

*Unranked concubine synergy:* An ordinary unranked concubine adds `0` clout while **Undecided** (zero dilution); once she **joins a Coalition**, she counts toward the 3-member minimum and unlocks a small `+3`–`+5` clout contribution *(tune)* plus extra eyes/hands for plots and defense.

### 3.3 Monthly Support Score & Anti-Flicker Cooldown

Once a month, each eligible harem member or palace officer scores every valid Leader (Empress, Active Dowager, Four Consorts, and Favored/Beloved climbers) across four factors:

1. **Personal Ties (Strongest):** Best Friend / Lover / Soulmate / Close Family **`+40`**; Friend / Extended Family / Patron (`var:hp_patron`) **`+25`**; Rival / Nemesis of that Leader = **hard block**; Rival / Nemesis of that Leader's `#1 Opponent` **`+20`**; `opinion ÷ 2` scaled.
2. **Shared Outer-Court Alignment:** Same Dynastic Cycle Movement or House/Dynasty **`+20`**.
3. **Coalition Archetype Fit:** Traditionalist **`+15–25`** (household kin, Just / Honest / Content / Zealous / highborn; boosted when a norm-breaker rises); Power-Hungry **`+15–25`** (Ambitious / Deceitful / Greedy / Schemer — note that a heavyweight Beloved High Consort prefers to **start her own** rival Power-Hungry coalition rather than serve another climber); Defensive **`+25–35`** (mothers of minor princes or consorts targeted by a Power-Hungry member, while a Power-Hungry threat exists).
4. **Conviction Threshold & 75% Cap:** If her top Support Score is `< 25` *(tune)*, or her top two choices are within `10` pts, she stays **Undecided**. If more than `75%` of the harem qualifies, only the top `75%` with the strongest Support Scores commit; the weakest `25%` stay Undecided.

- **Stability safeguards:** **`+10` loyalty inertia** toward her current leader **plus** `hp_coalition_switch_cooldown` (`days = 180–365`) on any join/leave (bypassed only if her leader dies, leaves court, or her coalition dissolves).

### 3.4 The Three Coalition Archetypes

| Type | Flag | Who Joins / Forms It | Goals & Behavior |
| :--- | :--- | :--- | :--- |
| **Power-Hungry** | `flag:power_hungry` | Ambitious, Greedy, Deceitful, or surging favored climbers. | Seeks top Favor, highest Ranks, Crown Prince title, and `waiqi` offices. Elevated plot rate targeting **non-members** who hold those prizes. Two rival climbers form **two separate** Power-Hungry coalitions. |
| **Defensive** | `flag:defensive` | Vulnerable mothers, targeted High Consorts, victims' friends. | Forms **only** when antagonized by an active Power-Hungry coalition. **Lingering window:** if no Power-Hungry threat remains, it lingers for **6–12 months** (`var:hp_def_linger`, e.g. `270` days) before disbanding so it does not vanish instantly when a rival leader dies. Members act as extra `scope:hp_plot_defender` shields for one another and their children. **Hardening flip:** if members/children suffer plots and culprits go unpunished (`hp_harem_plot.0101`), `var:hp_def_grievances` rises until `var:hp_coalition_type` flips to **`flag:power_hungry`** (*"the best defense is an offense"*). |
| **Traditionalist** | `flag:traditionalist` | Empress, active Dowager, household kin, highborn/virtuous consorts. | Passive while hierarchy is respected. Surges into action against **norm-breakers** (e.g., a lowborn appointed to High Consort, or a lower-ranked concubine out-favoring higher ranks). |

*(Deferred to Phase 4: **Secret members & Double-Agents**, avoiding 2× branching complexity in every tooltip, plot check, and UI row during v1.)*

### 3.5 Two Golden Rules Connecting Individual Authority & Coalitions

1. **Rule 1 — Automatic Leadership:** Inside any coalition, **the member with the highest Personal Authority % automatically becomes its Leader** (formal rank breaks ties). A junior member can never out-authorize her own leader; if a rising member like Wu Zetian overtakes her leader, she either takes over leadership or breaks away to form her own bloc.
2. **Rule 2 — Effective Authority Formula:** Only **Coalition Leaders** and **Independent** contenders compete for Main Authority:

$$\text{Effective Authority \%} = \text{Leader's Own Personal \%} + 0.5 \times \sum_{m \in \text{Consort Allies}} \text{Personal \%}_m + \sum_{o \in \text{Officers}} \text{Officer Bonus}_o \; \bigl(+\text{ optional Ruler Support } 8\text{--}10\%\bigr)$$

- **Why `0.5 × Allies` instead of `1.0 × Allies`:**
  - *Prevents weak mobs from hijacking the palace:* Three weak `11%` concubines pooling together reach `11 + 0.5×(11+11) =` **`22%` Effective Authority** — they gain defensive plot protection, **without** absurdly dethroning a solo **`30%` Empress**.
  - *Still rewards heavyweight alliances:* When **Noble Consort Liu (`26%`)** joins **Empress Wang (`29%`)** in a Traditionalist Coalition, Wang reaches `29 + 0.5×26 =` **`42%`** — add one aligned Palace Officer (`+3%` flat) or a couple of minor ICs and she hits **`45%+`**, unlocking *Keep the Peace* and *Palace Workshops*.

---

## 4. "Main Authority" Office, Eclipsed Empress & Task % Thresholds

### 4.1 Renaming `hp_harem_head_court_position` to **Main Authority**

- In Sovereign Four Consorts courts, use `court_position_asset` `localization_key` (same pattern as `hp_court_artist_court_position` → *Court Calligrapher*) to rename `hp_harem_head_court_position` to **Main Authority**.
- The office transfers automatically to whichever **Coalition Leader** or **Independent** holds the highest **Effective Authority %**.
- **The Empress remains the Empress:** Being eclipsed never strips her Empress title, Primary Spouse pedestal, or `+6` Favor claim points. Only formal deposition/demotion removes her title.
- **Rank-Tiered Takeover Margin (Hysteresis):**
  Computed using a simple 1–6 rank script value (Empress → Grand Consort → Other High Consorts → Imperial Concubine → Secondary Spouse → Unranked):
  - **Challenger is LOWER rank than incumbent:** **`+6%`** for 1 tier below, plus **`+3%`** for each additional tier *(capped at **`+15%`**)* *(tune)*:
    - *Grand Consort vs. Empress (1 tier below):* needs **`+6%`** ahead.
    - *Pure / Virtuous / Worthy Consort vs. Empress (2 tiers below):* needs **`+9%`** ahead.
    - *Imperial Concubine vs. Empress (3 tiers below):* needs **`+12%`** ahead *(e.g., if Empress Wang sits at `28%`, Wu Zetian takes over at `40%`)*.
    - *Unranked vs. Empress:* needs **`+15%`** ahead.
  - **Challenger is SAME rank as incumbent** *(e.g., Pure vs. Virtuous Consort)*: needs **`+8%`** ahead *(prevents bouncing between equals)*.
  - **Challenger OUTRANKS the incumbent** *(e.g., Empress reclaiming from an IC)*: **`+0%`** *(or `+2%`)* — pulling even lets a legally superior consort or the Empress reclaim Main Authority.
- **6-Month Lock (`hp_main_authority_locked`, `days = 180` on the ruler):** Whenever Main Authority changes hands, it cannot change again for 6 months unless the current holder dies, leaves court, or is imprisoned.
- **Automatic Patronage Hijack:** Because *Select Palace Beauties* and Head duties credit `var:hp_task_head`, whenever a rival or Empress Dowager holds Main Authority, newly recruited beauties enter court as **her** protégées (`var:hp_patron`) and duties win grateful harem members to **her** side.

### 4.2 Authority % Gates on Head / Main Authority Tasks

A fractured Inner Court cannot govern effectively. Gate tasks by the Main Authority holder's **Effective Authority %** *(with a `5%` deactivation buffer once started so a 1-point wobble does not cancel active tasks)*:

| Effective Authority % | Unlocked Tasks & Effects | Emergent Gameplay |
| :---: | :--- | :--- |
| **Any #1** | *Cultivate Graces*, *Select Palace Beauties (Any)* | Soft social leadership — whoever leads sets court fashion. |
| **`≥ 35%`** *(buffer `30%`)* | *Oversee Children*, *Targeted Beauties (Looks / Blood / Wits)* | Interfering in rival mothers' nurseries takes real clout. |
| **`≥ 45%`** *(buffer `40%`)* | *Keep the Peace*, *Run the Palace Workshops* | **Power vacuum = chaos:** in a fractured 3-way race where nobody reaches `45%`, *Keep the Peace* turns off and **harem plots surge** until someone consolidates control! |
| **`≥ 60%`** *(buffer `55%`, + Splendor 5)* | *Beauties: Paragon* + **Dominance Perks** | Inner-circle favoritism (`hp_fav_swayed`), child-heir Regency claim on the Emperor's death, and Eclipsed Empress deposition leverage. |

*Playtest tuning note (45% power vacuum):* Removing Palace Officers from the 100% denominator lifts natural percentages by ~3–5 points. During playtesting, watch whether fractured harems stay below `45%` for 5+ years straight; if coalitions form too slowly, lower *Keep the Peace* to **`40%` (buffer `35%`)** or lean on the Ruler Support nudge (`+8–10%`) to break deadlocks.

### 4.3 Eclipsed Empress & Movement Backlash

When a rival holds Main Authority over a living Empress (especially by `15–20+` Effective Authority points):

- **Plot Vulnerability:** The Empress loses her protective screen, making slander, theft-framing, witchcraft, and poison plots against her dangerous and plausible.
- **Deposition Leverage vs. Outer-Court Backlash:**
  - Normally, deposing a Chinese Empress carries massive **Legitimacy, Prestige, and Ministerial opinion** penalties.
  - A dominant rival eclipsing her (or exposing a plot against her) **slashes the deposition cost/penalties**.
  - **The Zhangsun Wuji Lock (*All Under Heaven*):** If the Empress is backed by `conservative_movement` while `conservative_movement` is currently **`var:movement_favored`**, deposing her still triggers **severe Movement backlash** (angry conservative governors, Legitimacy/Mandate hit, Dynastic Cycle catalyst). Without the DLC, the same check reads whether **Powerful Vassals & Councillors** back the Empress's house.

---

## 5. UI, Court Position Cleanup & Future Officers

### 5.1 Top Banner Bar & Coalitions Overlay Panel

- **Banner Bar (replaces Head vs. Keeper meter in Sovereign Four Consorts courts):**
  - **Left Portrait:** **Main Authority** holder (Empress, or whoever eclipsed her).
  - **Right Portrait:** **#1 Opponent** — the highest Effective Authority **non-backer** (automatically skipping coalition allies such as Noble Consort Liu when Liu backs the Empress!).
  - **3-Segment Bar Math:** Compute the middle segment explicitly as `max(0, 100 - (MainEffective% + OpponentEffective%))`. Because Coalition pooling, flat officer bonuses, and Ruler Support (`+8–10%`) are not strictly constrained to sum to 100%, **normalize the two ends proportionally only if `MainEffective% + OpponentEffective% > 100`**.
  - **Expand Button:** Opens an overlay panel (patterned on `gui/hp_harem_splendor.gui`) listing:
    1. Every **active Coalition** (type icon, combined Effective %, Leader, member portraits with each member's own Personal % contribution or flat officer bonus, and Defensive grievance state if applicable).
    2. **Independent Contenders** with their Personal % and outer-court backing tag (*e.g., Favored Conservative Champion*, *Daughter of Grand Chancellor*).
    3. **Undecided pool** count / %.
  - **Vassal / Minister Player View (*"Inspect Imperial Inner Court"*):** Because AI Sovereign Four Consorts Emperors run Authority & Coalitions when a player kinswoman is in their harem (Section 0), add a lightweight interaction/button on the AI Emperor (or on your kinswoman in his harem) that opens the **same overlay panel scoped to the AI Emperor** — letting a vassal/minister player watch her standing, see her Coalition and rivals, and intervene from the outer court.

### 5.2 Hiding the 13 Ranked Consort Slots from the Vanilla Court Tab

- Filter `grand_consort_court_position`, `pure_consort_court_position`, `virtuous_consort_court_position`, `worthy_consort_court_position`, and `imperial_concubine_court_position` out of `gui/00_hp_court_positions.gui` (both Available and Denied lists) and set `sort_order = -1000` in `common/court_positions/types/calyver_court_positions.txt`.
- Reuse the `hp_harem_keeper_picker` watcher in `gui/harem_window.gui` so Appoint buttons on `harem_sifei_pedestal` and `harem_imperial_concubine_pedestal` return straight to the Harem window.
- Add **per-holder Revoke buttons** on filled pedestals (binding each Imperial Concubine card to that specific character's position rather than `GetFirstEmployedOfType`).
- Because Grand Consort tasks are being retired (Section 1.4), hiding all 13 ranked slots behind the Harem window pedestals requires no extra task UI — only Appoint and Revoke controls are needed.

### 5.3 Step-by-Step Quick-Promote Button on Concubines

Replace the direct *"Promote to Spouse"* quick-action button on concubine cards (`gui/harem_window.gui`) in Four Consorts / Imperial courts with a one-rung ladder (grayed out with tooltip when the next rank has no vacancy):

1. **Regular Concubine** → ***Promote to Imperial Concubine*** (directly appoints `imperial_concubine_court_position`; grayed out if 9/9 full).
2. **Imperial Concubine** → ***Elevate to High Consort*** (auto-appoints if only 1 of the 4 seats is vacant; opens the High Consort seat-picker event if 2+ are vacant; grayed out if 4/4 full).
3. **High Consort** *(or any concubine in non–Four Consorts courts)* → ***Promote to Spouse*** (existing `arrange_marriage_interaction`; grayed out if spouse slots are full).

*(Direct right-click marriage to a regular concubine remains available and unrestricted.)*

### 5.4 Optional 4th Harem Tab ("Officers / Staff") & Harem Midwife

- **Move (hide from Court tab → show in Officers tab):** Mod-only harem officers (*Warden of the Children*, *Master of Entertainments*, and a future **Harem Midwife**).
- **Mirror (show shortcut in Officers tab, keep visible in Court tab):** Vanilla harem-adjacent posts (*Chief Eunuch*, *Lady-in-Waiting*, *Wet Nurse*).
- **Leave in Court tab only:** Whole-realm posts (*Court Physician*, *Food Taster*).
- **Disable duplicate vanilla `keeper_of_the_harem_court_position`** for players.
- **Harem Midwife concept:** Female officer (Learning + Intrigue; boosted by herbalist/physician/mystic/patient/compassionate). Applies a scaled `+0.1` to `+0.5` `health` modifier (`days = 45`) to **pregnant consorts & infants (age 0–3)**, reduces miscarriage / childbirth mortality across all consorts (especially concubines), grants `+1` favor claim backing, and acts as defense — **or, if corrupt/hostile, an insider risk** — for reproductive harem plots (`barren_herbs`, `bitter_herbs`, `bitter_milk`).

---

## 6. Inner Court → Outer Court Payoffs & Kingmaker "Throne Debts"

**Design rule:** Every 15–20% swing in Authority should touch a real CK3 resource the player cares about — **Gold, Legitimacy, Stress, Influence, Movement Power, Council/Ministry seats, or Heir safety** — rather than internal harem opinion alone.

### 6.1 Outer-Court `Waiqi` Leverage, Shield & Stakes

Because Pillar 4 feeds Outer Court → Inner Court, the reverse arrow (**Inner Court → Outer Court**) must carry real weight for both **Emperor players** and **vassal/minister players** whose kinswomen enter the AI Emperor's palace:

- **Conduit of Power:** A Favored, high-authority consort (or `#1` Movement Champion) feeds her natal House / close kin **Prestige, Influence, Movement Power, and stronger Ministerial / Council appointment odds**.
- **The Shield (*"Untouchable In-Laws"*):** Imprisoning, executing, revoking, or firing from a Ministry a close kinsman of the **Main Authority** or a **#1 Movement Champion** triggers severe backlash (Legitimacy / Stress hit, coalition outrage, or a confrontation event). Marrying a daughter into the palace becomes a real defensive strategy.
- **Stakes of Eclipse or Neglect:** When a rival coalition knocks a kinswoman down or leaves her Unfavored/Forgotten, her relatives lose their patronage buff and gain a clear motive to join opposing movements, withhold council support, or fund palace intrigue.

### 6.2 Kingmaker "Throne Debt" Hooks (Non-`pro_hegemon` Only)

When a Movement or Coalition backs a prince into the Crown Prince slot (or carries him through succession via Regency or Adoption Petition), that backing creates a **transactional political debt** owed by the prince once he takes the throne:

- **Ideological restriction:**
  - **Non-`pro_hegemon` Movements (`conservative`, `advancement`, `expansion`) & Power-Hungry `waiqi` blocs** treat backing an heir as a bargain — they expect leverage, offices, or favors when their prince becomes Emperor.
  - **`pro_hegemon_movement` loyalists** frame their loyalty around obedience to the throne and do **not** receive automatic movement hooks *(small optional exception: an ambitious close parent/brother may still push for a soft personal concession; none if `content` or `honest`)*.
- **Three Mandatory Guardrails:**
  1. **Strict Hook Cap (1–2 hooks max — no "hook soup"):** Grant **1 hook** to the `#1` kingmaker (Movement Leader or Coalition patron) and at most **1 additional hook** to the mother's closest landed kinsman / House Head.
  2. **Weak Hooks by default:** Use weak hooks for council/appointment/favor pressure; reserve **Strong Hooks** only for extreme kingmaking (e.g., winning a child's Regency or securing the Crown Prince seat via an Adoption Petition).
  3. **Delayed Grant on Ascension:** Never stamp throne-debt hooks onto a child heir (where they get burned on minor childhood interactions). Store them as a **Kingmaker Pledge** variable/flag on the prince/coalition, and cash them in **only on succession/ascension** (`on_title_gain` / `on_player_character_change`) via a Day-1 *"Debts of the Dragon Throne"* event.

---

## 7. Signature Political Events & 4-Phase Build Roadmap

### 7.1 Signature Events (Phase 4)

1. **Movement / *Dimu* Prince Adoption Petition** *(Empress Wang, Lady Liu & Li Zhong parallel)*
   - **Trigger:** The Empress or a Movement's `#1 Champion` has **no eligible inheriting son**, **low chance of bearing another child** (age, fertility, or low favor), and faces a rising rival with imperial issue.
   - **Eligible prince:**
     - *Any Champion / High Consort:* an orphaned prince, or the son of a dismissed, imprisoned, or disgraced concubine.
     - *The Empress specifically (*Dimu*, legal primary mother of all imperial children):* also any son of a low-ranking concubine or junior member of the Empress's own Coalition.
   - **Implementation note:** Do **not** use vanilla `set_mother` (which breaks biological lineage, genetics, and consanguinity). Store the bond as a **custom relation (`hp_adoptive_mother`)** so the biological mother stays on the family tree while `di_child`, Child Care, and Pillar 3 Authority count him as the adoptive mother's legal son.
   - **Consequences:**
     - Adoptive mother immediately gains **`+18` (Crown Prince)** or **`+5` (Prince)** in Pillar 3 Authority.
     - If granted, the petitioning Movement gains **`+100` Movement Power** using vanilla's `petition_change_movement_power_effect = { VALUE = 100 }` (`10_dlc_tgp_scripted_effects.txt`).
     - If refused, the Movement loses opinion / holds a grudge.
     - Living biological mother either bonds firmly with the Empress's Coalition out of gratitude — or spawns future drama if separated from her son or if a later favorite pressures the Emperor to replace the adopted Crown Prince.
2. **Outer-Court `Waiqi` Reactions:** Opinion and plot consequences when a minister's or governor's kinswoman is promoted, demoted, or falls into Unfavored/Forgotten.
3. **Eclipsed Empress Deposition Crisis / Crown Prince Dispute:** Multi-step pressure events from a dominant rival (`≥ 60%`) and her allied movement to depose the Empress or replace the Crown Prince.
4. **Authority-Gated Discipline & Defiance (`hp_can_discipline_consort_trigger`):**
   - Existing punishment/scolding events should check both `calyver_rank_is_superior_trigger = yes` **and** (in Sovereign Four Consorts courts) that the superior's Authority exceeds the target's — so an Empress at `20%` cannot punish a Worthy Consort holding `20%` or more.
   - The inverse condition (`calyver_rank_is_superior_trigger = yes`, but target has `≥` Authority) serves as the hook for **defiance events**, where an eclipsed superior tries to pull rank and is openly defied.

### 7.2 4-Phase Build Roadmap (Each Phase Playable Standalone)

| Phase | Deliverables | Result in Play |
| :--- | :--- | :--- |
| **Phase 1 — Ranked Consort Core & Cleanup** | `hp_claim_pts_rank` (IC `+3`, matching SS) + `hp_why_rank_for`, Splendor bonus, `0.30` upkeep parity, physical neglect immunity, retire GC tasks (redirect `gc_*` flags to Keeper/Main Authority duties), hide 13 slots from Court tab (+ Appoint/Revoke on pedestals), step-by-step Promote button. | Imperial China immediately feels balanced and clean before any new Authority math is added. |
| **Phase 2 — Individual Authority & Main Authority** | 5-Pillar Raw Clout + anti-dilution + ED activation rule, officers outside denominator (flat `+2–4%`), Part A/B Outer Court (`dynastic_cycle` Champion rule + `+2` stickiness + non-DLC fallback), **Main Authority** rename, tiered takeover margins + 6-month lock, task `%` gates (`35 / 45 / 60`, `Keep the Peace` tuned as needed), Banner Bar (with `max(0, 100 - ends)` overflow math), and targeted AI-Emperor activation for vassal players. | Live Empress vs. favorite vs. Empress Dowager power struggle with task paralysis when fractured, visible to both Emperors and vassal players with daughters in court. |
| **Phase 3 — Harem Coalitions & Panel** | Leader-centric multi-coalition storage (max 4–5, min 3 members, ≤75% cap), Support Score + `hp_coalition_switch_cooldown` (`180–365` days), *Power-Hungry* / *Defensive* (lingering `6–12` mo + grievance flip) / *Traditionalist*, officer joining, `Own + 0.5×Allies + Officer Bonus` Effective Authority, popup Coalitions & Authority Panel + *"Inspect Imperial Inner Court"* for vassal players. | Full multi-faction Inner Palace politics feeding straight into Harem Plots and Main Authority. |
| **Phase 4 — Reverse Arrow, Events, Officers & Deep Intrigue** | `Waiqi` reverse-arrow payoffs & Untouchable In-Laws shield, **Kingmaker Throne Debt** pledges & Day-1 *"Debts of the Dragon Throne"* event (1–2 weak hooks on ascension, non-`pro_hegemon`), *Dimu* / Movement Adoption Petition (`hp_adoptive_mother` + `petition_change_movement_power_effect`), Deposition crisis, `hp_can_discipline_consort_trigger` + defiance events, 4th **Officers** tab + **Harem Midwife**, and optional **Double-Agents** (*Whisper Network* integration). | Deep narrative drama tying Inner Palace, Outer Court, and imperial succession together for both Emperor and vassal players. |
