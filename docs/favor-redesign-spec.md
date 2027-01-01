# Harem Politics: favor and harem-children redesign (spec)

Status: agreed design, being built. Branch `favor-overhaul`. Last consolidated 2026-12-15 (build round).
Numbers marked *(tune)* are starting values to check in simulation and play.

---

## 0. Principles

1. **Favor has a source.** Every point comes from the base, money spent on the harem, the ruler's relations and
   interactions, or events. Nothing appears from thin air.
2. **Favor fades.** Without income, favor drifts down, so no one is locked at the top forever.
3. **Competition comes from sharing.** Consorts claim shares of the same pot, so a rival's gain is automatically
   everyone else's loss. The old crowding, pregnant-rival and newcomer penalties are deleted.
4. **Small harems stay level, big harems polarise.** A base split mostly evenly keeps 2–3 consorts out of Forgotten;
   in big harems the base is spread thin and the claims decide.
5. **The harem raises its children.** Mothers educate their own children; their standing, money and skills shape
   them until 16.
6. **AI harems are abstract.** Only the visible result (tier modifiers and looks) is simulated, but everything works
   if the player switches into an AI ruler.
7. **No congenital traits as outcomes.** Anything a child gains must not be inherited.

---

## 1. Favor structure

```
shown favor = Earned + Bonus            (capped 0–999; drives the tier)
```

- **Earned:** comes from base, pot, children's stakes won and ongoing relations. It fades (section 3).
- **Bonus:** one-off amounts from interactions and events, kept in separate buckets with their own fixed fade. The
  earned fade never touches them (section 8).
- **Kept from the old system:** the cap (964, 999 since 2026-12-31), the five tier thresholds, and the primary spouse's floor of 100 (unless
  imprisoned).

### Tiers

| # | Tier | Range |
|---|---|---|
| 1 | Forgotten | 0–99 |
| 2 | Unfavored | 100–299 |
| 3 | Neutral | 300–699 |
| 4 | Favored | 700–899 |
| 5 | Beloved | 900–999 |

(Until 2026-12-31: 97, 290, 675, 868 and at most 964. The user wanted round numbers; nothing else was scaled with them, incomes included, and old saves keep
their numbers.)

Two Beloved at once is allowed.

---

## 2. Monthly income (earned favor)

| Source | Who gets it | Amount |
|---|---|---|
| **Base** | Everyone | 30 + 6 per member a month. Half is split evenly, half by claim. |
| **Spending pot** | Shared by claim | Each member's upkeep × spending multiplier × **14 favor per gold** |
| **Children's stakes** | Their mother, if she wins them | Section 6 |
| **Ruler relation** | Only her | Friend +4, Best friend +6, Lover +6, Soulmate +10, Rival −8, Nemesis −16. (His opinion of her ÷ 20 is not built: it would feed back through the tier modifiers' opinion.) |

Upkeep and spending (unchanged):

| | Amount |
|---|---|
| Upkeep a month at Low | Spouse 0.3 gold, concubine 0.15, child 0.1, other harem member 0.1 |
| Multiplier | None ×0, Low ×1, Medium ×2, High ×4 |

### Reductions: three kinds

| Kind | Gold paid | Favor produced | Examples |
|---|---|---|---|
| **Efficiency** (positive reduction) | Lower | Unchanged | the Harem Keeper's authority (section 22l), perks, buildings |
| **Cuts** (negative reduction) | Lower | Lower, by the same share | Austerity, debt forcing cuts, regency |
| **Waste** | Higher | Unchanged | Incompetent Keeper (today's ×1.2), corruption |

Favor is produced from *nominal* spending minus cuts. Gold paid is nominal minus efficiency and cuts, plus waste.
Once every claim is met, half of what the pot has left is shared out among the claimants too, by claim, up to as much again as each claimed
(`hp_fav_spare_part`, `hp_fav_spare_most`, 2026-12-24). The other half is the Favor to Spare that raises Splendor.

---

## 3. Fade (earned favor only)

```
target = 20 × monthly income
Earned += (target − Earned) × r
```

The rate *r* changes **speed, not level**. Levels are always 20 × income.

| *r* | Half-life | Mood |
|---|---|---|
| 7.5% (maximum) | about 9 months | Volatile |
| 5% (default) | about 14 months | Normal |
| 2.5% (minimum) | about 27 months | Steady |

What moves *r* (computed **once per ruler** per update, so it's cheap):

| Direction | Causes |
|---|---|
| Faster | At war or leading armies, travelling without her, stress level 2+, Arbitrary/Impatient/Fickle |
| Slower | At peace and at court, Patient/Content/Trusting, old age |

War and stress also shrink the **base**: ×0.75 while at war, ×0.85 at stress level 2+ (both stack). Decided.

What steady income means:

| Monthly income | Settles at |
|---|---|
| 5 | about 100 (Forgotten/Unfavored line) |
| 15 | about 300 (Neutral) |
| 35 | about 700 (Favored) |
| 45 | about 900 (Beloved) |

For multi-month update rules, apply the step once per month covered (or the closed form).

---

## 4. Claims: what decides her share

**Claim** (favor a month) = claim points × 1.5 × spending × personality.

The richer the household, the more everyone in it asks for (`hp_fav_claim_mult_value`, 2026-12-31): None ×1, Low ×1.25, Medium ×1.5,
High ×2.25, Lavish ×3.5, for consorts and grown kin alike. The children's part of a claim is not multiplied, so a contested pot also keeps
children from being spoiled at High. Before this the pot outgrew the claims from Medium on, and spending more did little for the weak.

| Personality | Multiplier |
|---|---|
| Ambitious | ×1.25 |
| Arrogant | ×1.2 |
| Greedy | ×1.15 |
| Humble | ×0.85 |
| Content | ×0.8 |

A fully met claim of 30 sets her target at 600.

### Claim points

Her claim never drops below 1, except where noted.

| Group | Points |
|---|---|
| Base | 5 |
| Rank | Primary spouse +6, wife +3, elevated concubine +2, concubine 0 |
| Age | ≤20 +2, 21–25 +1, 26–30 0, 31–40 −1, 41–45 −2, 46+ −3 |
| Age against the others | Years younger (+) or older (−) than the average of the harem's *other* consorts: under 5 0, 5–8 ±1, 9–11 ±2, 12–13 ±3, 14+ ±4 |
| Outshining the others | Looks, body and match against the average of the other consorts: under 3 0, 3–4 ±1, 5 ±2, 6 ±3, 7+ ±4 |
| Beauty | Comely/Handsome/Beautiful +2/+4/+6; Homely/Ugly/Hideous −2/−4/−6 |
| Physique | Hale/Robust/Amazonian +1/+2/+3; Delicate/Frail/Feeble −1/−2/−3 |
| Intellect | Only while the Head runs the palace workshops (section 22k): Shrewd or Quick +4, Intelligent +6, Genius +8. Otherwise not counted. |
| Body traits | See the table below |
| Matching the ruler | Traits he likes (Seducer, Poet, shared Lustful or Gregarious, …) +2 each, max +6; traits he dislikes −2 |
| Motherhood | Pregnant +4 (+6 if the ruler has no children yet), or the father of the child a female ruler carries; +2 for each living child of the ruler, more for some of the grown, at most 12 (section 6) |
| Novelty | New arrival +3 for the first year |
| Backing at court | Head of the Harem or officers friendly to her: +1/+2, max +4 |
| Health | Ill or wounded −2, disfigured −3 |
| States | Imprisoned or banished: no claim |

**Body traits.** If the ruler has the same trait, a negative doesn't apply.

| Trait | Points |
|---|---|
| Fecund | **+4** |
| Giant | **+2** |
| Albino | **+1** |
| Pure-blooded | +1 |
| Strong / Weak | +1 / −1 |
| Dwarf | −3 |
| Hunchbacked | −3 |
| Scaly | −3 |
| Inbred | −4 |
| Clubfooted, Spindly | −1 each |
| Lisping, Stuttering | −1 each |
| Infertile | −1 |
| Disfigured | −3 |
| Blind, One-legged, Maimed, One-eyed | −1 each |
| Lover's Pox, Great Pox | −2 each |
| Infirm | −2 |
| Scarred, Bleeder, Wheezing | 0 |
| Leper, Incapable | No claim |

### Shaping the curve

- **Ruler temperament:** shares ∝ claim^γ. Default γ = 1; Lustful sharpens it (about 1.4) and Chaste flattens it
  (about 0.7). *(tune)*
- **Harem size** no longer sharpens the shares (2026-12-31): strong claims already win more than anyone can use, and what
  they win past 999 is lost on purpose (hogging weakens the others). It earns nothing, Splendor included.
- **Why the two comparisons are bent** (nothing near the average, more and more away from it): a straight line leaves the
  gap between any two consorts the same whatever the average is. Own age stays beside it because a harem that ages
  together never changes in comparison; only their own age can make it fade.

---

## 5. Fulfilment: paying out the pot

Each update:

1. **Floor:** everyone receives her even half of the base, whatever her claim.
2. **Priority:** three quarters of the Boost Favor consort's claim (the rest joins step 3; all of it until 2026-12-31). Next, the children's part of Favored and Beloved
   mothers' claims (section 6).
3. **The rest:** the remaining pot (the other half of base, plus spending) goes to the remaining claims, pro rata
   with the γ curve.

| Case | When it happens | Result |
|---|---|---|
| **Surplus** (pot > claims) | Small harem at High spending; imprisoned or banished consorts; motherless children; content, humble harems | The surplus becomes **Harem Splendor** (prestige and grandeur), not favor |
| **Shortfall** (claims > pot) | Big harems, low spending | Pro-rata cut. The unmet part becomes **grievance** (deferred: section 21) |

Two passes are needed: all claims are stored first, then paid out. The current pool already does this, with a
one-month lag.

---

## 6. Children in the pot

### Stakes and needs

- Each child under 16, at the ruler's court, whose mother is in the harem, is a household member. They bring a
  **stake** to the pot, but **can't claim it**.

  | Spending | Stake |
  |---|---|
  | None | 1.0 (basic upkeep, from base) |
  | Low | 1.4 |
  | Medium | 2.8 |
  | High | 5.6 |

- **Need** is a fixed 1.0 a month. A Stewardship mother lowers it (section 15).
- **Their mother claims** her own claim plus her children's stakes. She has to win them like everything else.

### Pressure from top consorts

The children's part of her claim is multiplied by her tier:

| Tier | Children's part |
|---|---|
| Neutral or below | ×1.0 |
| Favored | ×1.2 |
| Beloved | ×1.4 |

In a shortfall it's also paid with priority. The tooltip shows "claimed in her children's name: +X". For scale,
a Beloved mother with 3 children at High wins about +7 a month extra.

### How she splits what she wins

| Mother | Share passed to the children |
|---|---|
| **Nurturing** (Compassionate, Generous, Humble, Honest) | 100%, and she redirects up to **25%** of her own income, but only as much as brings each child to Pampered (2.0 × need) |
| **Balanced** (default) | 60% |
| **Self-serving** (Greedy, Arrogant; Ambitious only makes a Kingmaker, 2026-12-31) | 35%; she keeps the rest, including what she claimed in their name |
| **Neglectful** (Callous, Sadistic) | 15% |
| **Kingmaker** (Ambitious with a son who can inherit) | Sons who can inherit as Nurturing (with pressure); daughters 20% (the other way round where the succession favors daughters; either where it favors neither, 2026-12-30) |

What each child receives each month adds to their running care total (section 12).

### Children make their mother matter (`hp_claim_pts_children`)

Claim points of her own, beside the stakes she claims in her children's name: the stakes are the children's, to pass on
or keep; the points are what being their mother is worth to the ruler.

| The ruler's child | Points |
|---|---|
| Any living child, son or daughter | +2 |
| Landed (of the sex the succession favors), grown | +3 (count) / +5 (duke and above) |
| Heir (the primary heir), at any age | +6 |

- Capped at +12 in total.
- Nothing if the child is dead or disinherited, or grown and imprisoned or hostile to her.
- Idea: a child raised Pampered backs her more, and one raised Harsh by a Self-serving mother backs her less.

---

## 7. Interactions

### Summon to Chambers

- Favor counts at most once a month per consort.
- Success gives +8, +12 or +18 (normal, good, very good) into the Intimacy bucket; failure −8.
- You can still summon every 12 days for heirs; the extra nights just don't add favor.

### Shower with Gifts (new)

- Spend gold in Modest, Generous or Lavish amounts: one, three or six months of income (at least 10, 25, 50 gold).
- She values them +25, +60 or +120 favor in her Gifts bucket. (Built this way instead of "2× the pot rate", which made
  gifts nearly free: a gold in the pot is worth about 14 favor of earned movement.)
- Opinion +10, +20 or +30. Once a year for each consort (2026-12-31; before, her personality counted, ×1.5 or ×0.75, and a second gift
  within six months was worth half).

### Boost Favor (existing interaction, reworked)

- Her claim points count ×1.5, and three quarters of her claim are paid first in fulfilment (`hp_fav_boost_first`).
- The prestige cost, the 3-year duration, one consort at a time, and 4+ consorts are all kept.
- **Moving it** (2027-01-01): boosting another moves it to them at once, and whoever had it takes it as with Stop Favoring. The heading of the Consorts in the Household
  tab names who has it and for how long, with a button to stop, or says that no one does (`var:hp_boosted_consort`, `hp_harem_note_boosted_effect`).
- The +24 lump and the catch-up gains are removed.

---

## 8. Bonus buckets (fixed fade; never the earned fade)

| Bucket | Filled by | Fade | Cap |
|---|---|---|---|
| Intimacy | Summons | −6 a month | +60 |
| Gifts | Shower with Gifts | −5 a month | +150 |
| Events | Event favor gains and losses | −8 a month toward 0 | ±192 |

A single event is capped at ±96. The existing gain/loss effects keep their names but are **halved** so the ladder fits:
huge 96, big 72, medium 48, moderate 24, minor 12, micro 6. Negative event amounts fade back up toward 0 at the same rate.

---

## 9. AI harems (abstract)

- **No money, no pot, no buckets.**
- **Yearly scoring**, and also when the harem changes: each consort's claim points (same function), plus relations.
- **Tiers by rank and harem size:**
  - 2–3 members: Favored needs a clear lead, otherwise Neutral.
  - Mid-sized: about one Favored or Beloved at the top.
  - Big: the bottom quarter becomes Forgotten.
- **Only the tier modifier is set** (driving looks). `var:favor` is set to the middle of the tier.
- **Children:** care comes from the mother's tier (the old mapping: Beloved 85 down to Forgotten 15, no spending
  term).
- **Player switches into an AI ruler:** the first update sees that the full system isn't set up. Earned starts from
  `var:favor`, buckets start at 0, spending starts at None, and claims are computed fresh. It works from month one.
- **Player ruler becomes AI:** the stored favor stays; abstract scoring takes over.

---

## 10. Neglected concubines (Unfavored and Forgotten)

All are our own `hp_` modifiers, **with no fertility effects** (the tiers already lower fertility).

| Condition | Tier | Effect |
|---|---|---|
| Threadbare | Unfavored | −10 attraction |
| Neglected Quarters | Unfavored | −0.25 health, +15% stress gain |
| Underfed | Unfavored | −0.25 health |
| Unattended | Unfavored | −1 diplomacy, −1 stewardship |
| Mocked | Unfavored | **+2 intrigue**, +10% stress gain, −10 opinion from other harem members |
| Malnourished (replaces Underfed after 6 months at Forgotten) | Forgotten | −0.5 health, −10 attraction |
| Ailing | Forgotten | Yearly chance of vanilla Ill |
| Forsaken | Forgotten | +25% stress gain; after 3+ years, a chance of vanilla Depressed (a lifelong trait) |
| Pawned Jewels | Forgotten | **−0.3 monthly prestige *(tune)*** (no claim points since 2026-12-31): she sells her jewels to get by |
| Bitter | Forgotten | +2 intrigue, −20 opinion of Favored and Beloved consorts. Feeds the intrigue plots and later grievance. |

- **Chance:** each update, 4% at Unfavored (at most 2 conditions) or 8% at Forgotten (at most 3). High spending
  halves it; None multiplies it by 1.5.
- **Returning to Neutral removes all of them.** Lifelong traits gained along the way stay.
- Wives are exempt. Elevated concubines get no extra protection; their claim and children already back them.

---

## 11. The household and the UI

- **Children stay in the household until 16.** At 16 the ruler's sons leave (daughters, for a woman's harem); a
  child of the harem's sex stays while unmarried (§22c). Past 16 there is no upkeep, no stake, no need.
- **A child away from court** (a ward elsewhere or a hostage) pauses: no stake, no need, no care year.
- **A child whose mother is gone or outside the harem:** their stake goes unclaimed. Orphans are handled later.
- **Household tab:** consorts, then a **Children** section, then a **Family** section (§22c). Harem children have a
  **care bar**; everyone else in the household a **kept bar** at the household's spending.
- **Children tab:** renamed **Adults**, listing only grown children. Each row can show which mother they back, their
  claim points, and their traits.

### Care bar

- Five bands, styled like the favor bar but in a different scheme, with **no number shown**.

  | Band | Colour (RGB) |
  |---|---|
  | Harsh | Night blue 52,58,94 |
  | Hardship | Steel 64,98,128 |
  | Ordinary | Teal 58,128,122 |
  | Pampered | Green 110,160,84 |
  | Over-pampered | Gold 214,176,72 |

- A marker shows where this year's care stands; the tooltip names the level and what's driving it.

---

## 12. Care (replaces the old care input and the lifelong upbringing modifiers)

Names in the game since 2026-12-30 (the user's choice; this document and the keys keep the old ones): Harsh = **Neglected**, Hardship = **Overlooked**, Ordinary = **Ordinary**, Pampered = **Cherished**, Over-pampered = **Spoiled**.

### Input

Since 2027-01-01 care is a bar that slides toward a target, as favor does: section 22x. (Before: what the mother passed on against a need of 1.0, added up over the year.)

### What a level does for the year

Replaced every birthday; everything ends at 16.

| Level | Health | Mortality | Studies (section 22m) |
|---|---|---|---|
| Over-pampered | +0.25 | ×0.3 | −10%, none for Diplomacy and Stewardship; −2 prowess |
| Pampered | +0.5 | ×0.3 | +10% |
| Ordinary | — | ×1 | — |
| Hardship | −0.25 | ×2 | +10% Martial and Intrigue |
| Harsh | −0.5 | ×3 | +5%, +20% for Martial and Intrigue: hard years make better scholars (the user's design) |

- **Mortality** works as now: base 3%/yr under 6, half that from 6 to 9, scaled by the Child Mortality game rule.
- Weak, rolled during childhood, is kept.
- **The old lifelong upbringing modifiers are removed:** Pampered, Spoiled, Hard Upbringing, Forged in Adversity,
  and the adult skill-growth birthday rolls. *Save migration:* strip them from existing characters.

### Education

Since 2026-12-29 the household's studies are our own system: section 22m.

---

## 13. Child conditions: 8 per tier, in pairs

### Rules

- **No congenital traits.** Strong and Weak are allowed (not genetic in 1.21).
- **Shrewd and Dull are not used** as outcomes. They're intellect, which the user's future system covers.
- **Vanilla Sickly** (child health −2.5, removed at 6) is used for the under-6 version of the Harsh illness
  condition; our own condition covers ages 6–15.
- **Outcomes are varied, not just personality.** Each condition's lifelong outcome draws from:
  - a personality trait;
  - a permanent skill point;
  - a rank-1 lifestyle trait (Hunter, Blademaster, Reveler, Herbalist, …);
  - lifestyle XP at 16;
  - a relation (friend, rival, bully/victim);
  - Strong/Weak;
  - Scarred;
  - a fitting vanilla nickname, where one exists.
- **Personality slot:** vanilla allows 3 personality traits. An outcome adds one if there's room; otherwise it
  replaces a non-conflicting one.

### Hardship ↔ Harsh

| Hardship | Harsh | Effect until 16 | Lifelong outcomes |
|---|---|---|---|
| **Underfed**: −0.25 health, −1 prowess | **Malnourished**: −0.5 health, −2 prowess | | Weak (8% per year held); −1 prowess permanently |
| **Catches Chills**: −0.25 health | **Fevers** (6+): −0.5 health, illness chance. Under 6: vanilla **Sickly** | | Herbalist (learned remedies); +1 learning |
| **Teased** | **Bullied** | Vanilla bully/victim relation with a better-kept half-sibling | Shy, Paranoid, Craven or Wrathful; the victim relation carries on |
| **Eavesdropper** (was "Roams the Halls"): +1 intrigue, +1 diplomacy | **Shadow-eyed** (was "Left to Fend"): +2 intrigue | | Deceitful or Ambitious; +1 intrigue permanently; intrigue lifestyle XP |
| **Toughened**: +1 prowess | **Scrapper** (was "Rough knocks"): +2 prowess, scuffles | | Scarred; Brave or Wrathful; +1 prowess permanently |
| **Withdrawn**: −1 diplomacy, +1 learning | **Silent Child**: −2 diplomacy | | Shy or Patient; +1 learning permanently |
| **Envious** | **Resentful**: −15 opinion of the father and of Pampered half-siblings | | Vengeful or Ambitious; rivalry with a half-sibling |
| **Chores**: +1 stewardship | **Drudgery** (was "Servant's Labour"): +1 stewardship, +1 prowess | | Diligent; Strong 2% a year; +1 stewardship permanently |

### Pampered ↔ Over-pampered

| Pampered | Over-pampered | Effect until 16 | Lifelong outcomes |
|---|---|---|---|
| **Well-Fed**: +0.25 health, +1 prowess | **Overfed**: −1 prowess | | Strong (3% a year) / Gluttonous |
| **Tutored**: +10% studies | **Tutors Dismissed**: −10% studies | | +1 in the focus skill / learning lifestyle XP lost |
| **Attended**: mortality ×0.5 | **Sheltered**: −1 martial, −1 prowess | | Physician's lessons (learning XP) / Craven, Shy or Trusting |
| **Doted Upon** | **Indulged** | | Gregarious, Trusting or Content; friend with mother / Lazy, Arrogant, Impatient or Greedy |
| **Courtly Manners**: +1 diplomacy | **Haughty**: −1 diplomacy | | +1 diplomacy permanently; Honest or Patient / Arrogant |
| **Arms Lessons**: +1 prowess, +1 martial | **Little Tyrant**: the *bully* side of vanilla's relation | | Blademaster or Hunter rank 1; Brave / Wrathful, Arbitrary or Callous |
| **Books and Scrolls**: +1 learning | **Daydreamer**: −1 learning | | +1 learning permanently; Diligent or Patient / Fickle or Lazy |
| **Playmates**: +1 diplomacy, friend chance | **Entitled** | | Gregarious; Reveler rank 1; a friend for life / Ambitious or Greedy |

**Rising above it:** 4+ hard years plus education rank 3 or better gives a chance of Diligent, Brave, Stubborn or
Strong.

### Moving between tiers

1. **Holding and gaining.** A child holds at most 1 condition at Hardship or Pampered, 2 at Harsh or Over-pampered (2026-12-30; 3 before). What is too many
   goes at random on the birthday. A plot's condition takes the place of another. Each birthday rolls one new condition from their
   current tier: 20% at Hardship or Pampered, 30% at Harsh or Over-pampered (2026-12-31; 40 and 60 before).
2. **One tier on the same side:** every held condition turns into its counterpart (Underfed ↔ Malnourished, …).
3. **Ordinary:** conditions linger; each has a 50% chance to clear on each Ordinary birthday.
4. **Crossing sides:** all old conditions clear at once.
5. **At 16:** every condition and care modifier ends; traits gained along the way stay. Lifelong outcomes are rolled
   from the conditions held at 16, plus the per-year rolls along the way.

### Martial mothers

- Her children **don't receive lifelong traits from poor conditions**: Weak and the negative personality outcomes.
  The conditions themselves still apply until 16.
- Her children gain a yearly chance of +1 prowess: 2% per point of her Martial, up to 30%.
- No protection role; Intrigue covers that.

---

## 14. Guardianship and focus

### Mothers are guardians

- Each mother is guardian of all her own children under 16.
- Offer Ward, Offer Guardianship and Remove Guardian are closed for harem children. Educate Child is vanilla's own: it is only for children without
  a guardian.

### Focus

- **In a player's harem the mother teaches her best skill**, whatever the child is like (Mothers' Choice, 2026-12-29; the user has plans for two
  more policies). In an AI's she chooses from the two focuses matching the child's childhood trait, taking the one she's better at:

  | Childhood trait | The two options |
  |---|---|
  | Charming | Diplomacy or Intrigue |
  | Curious | Diplomacy or Learning |
  | Rowdy | Martial or Intrigue |
  | Bossy | Martial or Stewardship |
  | Pensive | Stewardship or Learning |

- **Locking the button:** an `is_valid` condition on vanilla's 5 education focuses greys the button for harem
  children, with the tooltip **"The harem handles the education of the child."** When the mother sets the focus,
  the script briefly unlocks it. This overrides vanilla's education focus file.

**The father may still change the focus** (any focus) if he has one of:

| Kind | Traits or conditions |
|---|---|
| Lifestyle | Family Hierarch (Patriarch/Matriarch), Overseer, Scholar, Theologian, Administrator, Seducer, Diplomat, August |
| Culture | The Storytellers tradition (vanilla's better ward education) |

### Game rule: Harem Education

| Option | Effect |
|---|---|
| **The harem decides** (default) | Everything in this section |
| The harem decides, the father picks his heir's focus | As default, but the focus of his primary heir is always unlocked |
| The harem decides, the father picks the focus | Mothers are guardians, but the focus is unlocked |
| Vanilla | The player assigns guardians and focus; the harem still drives care |

---

## 15. Mothers by skill

| Skill | Effect on her children |
|---|---|
| **Learning** | Counts for her teaching, whatever the subject (section 22m). Lower child mortality (her medical knowledge). Quick, Intelligent and Genius add to it: a hook for the future intellect system. |
| **Diplomacy** | Recruits helpers: her friends at court (1 helper, +1 per 6 Diplomacy, max 3). +3% studies each when better than her in the focus. Helpers can never be guardians. |
| **Stewardship** | Need ×(1 − 1.5% per point), never below 0.8. Her children reach the same care level on less, and she keeps the rest. |
| **Intrigue** | Plots (section 16). Also her children's defence. |
| **Martial** | Section 13: immunity from poor-condition lifelong traits, plus prowess growth. |

---

## 16. Intrigue: hidden plots

Harem characters aren't playable, so plots are **hidden events**, not schemes.

### Who plots, and against whom

- **Who:** consorts with Intrigue as a strong skill, or Deceitful, Ambitious, Callous or Schemer. Bitter or Mocked
  concubines are more likely.
- **Targets:**
  - A **childless** plotter goes after the **mothers**, especially Favored and Beloved mothers and pregnant rivals.
  - Once she has a child, her focus **shifts to the other mothers' children** (rival heirs first), with occasional
    plots against mothers.
- **Frequency:** one plot at a time per consort, rolled about twice a year, with a cooldown.
- **Chances:** both success and discovery compare her Intrigue with the defender's: the target (or the target
  child's mother), the Harem Keeper (or a Chief Eunuch, where there is one), and the Head of the Harem.

### Four outcomes

| Outcome | What happens |
|---|---|
| Succeeded, unnoticed | The effect lands and a hidden **secret** is created: a custom secret type, or vanilla's murder secret for murder. It can come out later through vanilla's discovery or a yearly check by the victim's mother or the Chief Eunuch. |
| Succeeded, caught at once | The effect lands and the plot is exposed: large opinion losses with the victim (or mother) and the ruler, plus an event-favor loss. The player gets an event to punish her. |
| Failed, caught | No effect; opinion losses only. |
| Failed, unnoticed | Nothing happens. |

### Plots against children

| Plot | Effect |
|---|---|
| Starve the Nursery | Diverts part of the child's share; care drops for a year |
| Bitter Milk | Fevers (vanilla Sickly under 6) or vanilla Ill |
| Bribe the Tutor | −15% studies for a year |
| Turn the Nurses | Underfed or Teased |
| Encourage the Bully | Vanilla bully relation against the child |
| Poison Tongue | The father's opinion of the child −15 |
| Sow Discord | Rivalry between half-siblings |
| Accident in the Gardens (Callous only) | Wounded or Scarred |
| Murder (Callous + Ambitious; sons ahead in succession only; low odds) | Vanilla's murder secret and consequences |

### Plots against mothers

| Plot | Effect |
|---|---|
| Whispers | An event-favor loss for the target |
| Ruined Gown (before a feast or audience) | An event-favor loss; a chance of Threadbare |
| Turn Her Maids | Unattended |
| Steal Her Jewels | A prestige loss, or Pawned Jewels for a concubine |
| Tainted Dish | Vanilla Ill |
| Barren Herbs | Fertility −50% for a year |
| Lure Him Away | Her Intimacy bucket −20 |
| Accuse of Infidelity | An opinion loss with the ruler; exposes a real lover secret if she has one |
| Frame for Theft | An opinion loss with the ruler; a chance of a short imprisonment event |
| Provoke Her | She lashes out in front of the ruler: opinion and event-favor loss |
| Expose a Secret | Reveals one of her real vanilla secrets |
| Bitter Herbs (pregnant rivals) | Miscarriage |
| Murder (Callous + Ambitious, against the top rival; low odds) | Vanilla's murder secret and consequences |
| Frame a Rival | On discovery, a chance the blame falls on another consort instead |

Murder and miscarriage plots are kept, as decided.

---

## 17. Game rules

| Rule | Options |
|---|---|
| Favor updates (existing) | **Monthly** (default), bimonthly, … |
| Child Mortality (existing) | Off / Low / Normal / High / Very High |
| **Harem Education** (new) | Section 14 |
| **Titles for Harem Children** (new) | **Blocked** until they come of age (default; the option from 13 went 2026-12-30) / Allowed. At a player's court it covers every child of the household |

**Why the title rule:** granting a title to a young child would pull them out of the household and the mother's
guardianship, which escapes the system. Inherited titles are unaffected; only titles the ruler grants are blocked.
*Implementation:* find the vanilla grant-title interaction(s) or shared trigger and add the check; avoid
whole-file overrides if possible.

---

## 18. Display

- **Favor bar:** unchanged (Forgotten grey, Unfavored red, Neutral tan, Favored rose, Beloved pink).
- **Care bar:** section 11.
- **Tooltips:**
  - Claim: grouped lines (rank, age, looks, body, matching, motherhood, novelty, backing, health), then
    "Claim X, received Y".
  - Income: base / pot / children / relation / buckets.
- The 200-factor breakdown is gone.

---

## 19. What gets deleted from the old system

- The 4,500-line `favor_points_additions` / `favor_points_subtractions` formula: crowding penalties (counted twice
  today), pregnant-rival penalties, newcomer penalties, relation catch-up bonuses, the dead "recently in his bed"
  term, and the Boost Favor catch-up.
- The care input from the mother's tier plus spending (AI children keep it).
- The +6/+4 education points per Pampered year.
- The lifelong upbringing modifiers and the adult growth rolls.

---

## 20. The fifth spending level: Lavish (active since 2026-12-22)

A fifth household spending level above High (**Lavish**, level 4), chosen with a Keeper's task. It needs Splendor level 5
(Opulent) to start, and stays if Splendor falls later.

| Table | Level 4 value |
|---|---|
| Upkeep multiplier | ×8 |
| Children's stake | 11.2 |
| Harem's part of Baseline Splendor | ×1.5 (section 22k) |
| Neglect condition chance | ×0.25 |

- `calyver_harem_spending_level` may return 0–4; script checks use `>=`/`=` so 4 needs no new branches beyond these tables.
- The task: hp_harem_keeper_task_spending_lavish.
- What it did for the children's education moved to the Children's Education (section 22k).

---

## 21. Deferred (keep in mind)

- **Grievance:** unmet claims lead to stress, rivalry with whoever was paid most, jealousy events and schemes. Build
  once the base system works.
- **Orphans:** children whose mother is gone or outside the harem, and children beyond the 5 ward slots. Fostering
  by another consort or the Head of the Harem.
- **The intellect system** (the user's own design): plugs into claims, Learning mothers and child outcomes.
- **More ideas about children** from the user.

---

## 22. Decided in the build round, and notes

- The reserved tier is a **spending** level (section 20).
- The father's primary-heir focus is an option of the Harem Education rule.
- Nurturing redirect: 25% (section 6). War and stress shrink the base (section 3).
- Lifelong outcome chances and the 3-condition cap: the user will test in play and tune later.

---

## 22b. Built as (build round, 2026-12-15)

- **Engine:** `common/script_values/hp_favor_source_values.txt`, `common/scripted_effects/hp_favor_source_effects.txt`,
  `common/scripted_triggers/hp_favor_source_triggers.txt`, `events/harem_politics/consort_favor_events.txt`
  (0002 player update / AI scheduling, 0010 AI yearly score). The old formula (favor_points and its additions and
  subtractions, about 4,600 lines) is deleted; the old starting valuation `initial_favor_valuation` is kept for the
  events that still use it, and new consorts entering through the engine start from `hp_fav_initial_value`.
- **Shares in a short pot** use a linear sharpening, weight = demand × max(0.2, 1 + k × (demand ÷ average − 1)), since
  CK3 script has no power function. For a Chaste ruler (k below 0) it is demand + |k| × (average − demand), so that a greater claim always
  gets more.
- **The yearly "Increasing a consort's favor" event** (consort_favor_valuation.0006, a favor bump from nothing) is removed.
- **Neglect conditions** added by the harem (var `hp_neglect_by_harem`) clear at Neutral; timed ones added by plots
  run out on their own.
- **Debug decisions:** `common/decisions/hp_test_decisions.txt`.

- **Review-fix round** (GPT-6.2 Sol and Claude Opus 5.5 reviews):
  - The pot pays **three quarters of a boosted claim first, then the children's part of Favored/Beloved mothers**, then the rest; in a short pot,
    what capped claims leave over is shared once more among those still short (exact in one round), so nothing goes to
    splendor while a claim is unmet. At None spending the children's stakes come out of the base; above None, stakes of
    children no harem mother claims for join the pot unclaimed (and so splendor).
  - The target is no longer capped before the step (earned is capped after it).
  - Claim-point groups are stored per update (`hp_fav_pts_*`) and harem children are marked (`hp_fav_hkid`); the Head of
    the Harem is stored on the ruler (`hp_harem_head`).
  - Favor refreshes (events, gifts, nights) apply the primary spouse's floor and end harem neglect at Neutral at once,
    without needing `scope:harem_liege`. Bucket adds are capped per add (events ±96) and per bucket (intimacy −24 to 60,
    gifts 0 to 150, events ±192). A refused night counts inside the same once-a-month gate.
  - A consort entering a harem drops whatever she kept from another household (`hp_fav_liege`); Novelty applies to
    consorts with the marriage effects' `flag_new_consort` on their first update.
  - Event favor for characters outside the favor system (no `var:favor`) keeps the old timed tier modifiers.
  - Neglect conditions are owned per condition (`hp_neglect_own_<name>`); Bitter's resentment is its own opinion
    (`hp_neglect_bitter_opinion`) and is removed with it; illness goes through vanilla `contract_disease_effect`.
  - AI harems: scored on `yearly_playable_pulse` only (no monthly AI work); the AI score sets favor to the tier middle
    and drops buckets. `on_player_character_change` moves the full system's state with the player. The world clean-up
    of former consorts runs once a year (January).
  - Jealousy runs only when a consort rises into Favored or Beloved. Leper: no claim. Landed-son backing is sons only
    (a daughter who is or married a ruler gives 2).
  - Focus lock keeps the focus the child already holds valid and locks every harem child under the harem/heir rules;
    a ward leaving court frees the slot at once (`on_leave_court`); harem children are filtered out of the guardian
    pickers.
  - More debug decisions (19 in all) in `common/decisions/hp_test_decisions.txt`.
- **Vanilla overrides, full list** (compatch): `common/focuses/00_education_focuses.txt` (whole file); by key
  `offer_ward_interaction`, `offer_guardianship_interaction`, `make_child_learn_language_interaction`,
  `remove_guardian_interaction_available_ward_trigger`; since 2026-12-29 `wet_nurse_court_position_unlocked_trigger` and the task
  `court_tutor_teach_kids` (section 22m), and no longer `educate_child_interaction` or vanilla's education effects;
  `can_be_granted_titles_by` (already overridden).
- **Deliberate simplifications:** Mocked is −5 opinion from everyone (a modifier can't target harem members only);
  the base counts consorts, not every household member.

## 22c. Household round (2026-12-15)

- **Who lives in the household** (`hp_household_member_trigger`, `calyver_concubine_standing_triggers.txt`). The
  harem's sex is the one opposite the ruler's; "mother" means the parent of that sex. Always unmarried, no one's
  concubine, a courtier, and not a consort.
  - The ruler's own children: under 16, and past 16 while unmarried if of the harem's sex.
  - Other kin (`hp_household_kin_trigger`): close or extended family by blood; step family (a consort's child by
    another; a step-parent, any spouse or concubine of the ruler's parent, now or before, even after the parent's death;
    a step-parent's child); and the children of a
    step-sibling or step-child. They live there under 16 if their mother lives in the harem (a consort, or unmarried
    kin living there) or they are orphans (no living mother; the other parent may live); past 16 only if of the
    harem's sex.
  - This replaces the old puberty rules (siblings before puberty; a parent, aunt or sibling of the harem's sex past it).
- **Tabs and sections (rebuilt 2026-12-29):** Household has the Consorts and the Family (grown kin); **Children**, in place of Adults, has the Young
  Children (everyone under 16 in the household: the ruler's own, then their brothers and sisters, then the others; the care bars are here) and the
  Grown Children (the old Adults rows, wherever they live). One set of sort buttons for both sections of a tab, in matching places: Condition (default: favor,
  or the kept bar), Rank (or kinship), Age, Children for the Household; Condition (care), Gender, Age (default), Opinion for the Children.
  Guardian buttons only with the Vanilla education rule.
  Rows for the ruler's children name their other parent; rows for other minors name their living mother, or "Orphan". A child of the ruler's with no other parent on
  record has "Unknown". Names are linked.
- **Headings that stay:** each section has a list of its own under its heading, since the interface can't read how far a list is scrolled. The first
  section takes the room there is; the second always shows two rows (233 px), or takes all of it when the first is folded or empty.
- **Relation line:** one relation only, vanilla's `RelationToMeShort` ("Your Daughter"); the step relations' own names come first.
  Lists: `hp_harem_by_*` (consorts), `hp_harem_kin_list`, `hp_harem_young_by_*`, `hp_harem_kids_by_*` (grown).
- **Starting values:** a harem child's care starts on joining (birth, the window, or the next update) from the mother's
  favor (Favored/Beloved Pampered, Neutral Ordinary, Unfavored Hardship, Forgotten Harsh), seeded into the care-year as
  one month at that level's middle (`hp_care_start_effect`).
- **Kept bar:** everyone else in the household but the ruler (`hp_kept`) has `var:hp_kept_bar`, starting at 52
  (Ordinary) or 75 (Pampered) for the Head of the Harem, and moving a sixth of the gap a month toward the spending's
  target: None Hardship, Low or Medium Ordinary, High or Lavish Pampered (`hp_kept_bar_value`; never Over-pampered).
  It is dropped when they leave. Minors among them are judged each birthday where the bar stands
  (`hp_care_kept_child_trigger`), with conditions and their marks at 16. Adults: display only.
- **Childbirth:** a concubine who dies within a week of bearing her keeper's child, the child living and healthy (not
  sickly or ill), is elevated in death when his rite has either elevating Concubine Mothers doctrine (the child's gender
  and recognition don't matter). Dying while pregnant does not count.
- **Harem Keeper:** a eunuch gets the Keeper's own bonus only (20 now); the eunuch tradition's +30 (inside vanilla's
  `general_aptitude_bonus`) no longer stacks (`hp_keeper_general_aptitude_bonus`, a copy without it).
- **Focus:** Seducer joins the traits that let the ruler change a harem child's focus (Administrator was already there).
- **Favor tooltip:** the bonus favor lines and the tier thresholds are gone.
- **Focus button:** greyed out in the Household row while the harem holds the child's focus (`hp_harem_focus_locked`);
  the separate greyed guardian button for harem-educated children is gone.

## 22d. The household's grown kin as claimants (2026-12-18)

- **Who:** every grown member of the household (`hp_kin_claimant_trigger`: unmarried kin of the harem's sex at court,
  the ruler's own daughters among them; valid as a consort is: alive, capable, not in another's prison).
- **Cost and stake:** each costs a spouse's upkeep (0.3 at Low) and so brings a spouse's stake to the spending pot; she
  counts as a member for the base (+6) and takes an even share of its floor. Children of the household other than the
  ruler's cost a child's upkeep; their stakes come in through whoever claims for them, or unclaimed (to splendor).
- **Claim:** as a consort's (points x1.5 x personality), from her own claim points: kinship (his mother 6, grandmother
  5, his daughter 4, sister or step-mother 3, aunt 2, other 1), heading the harem 3, seniority (25+ 1, 35+ 2, 50+ 3),
  his regard (his opinion of her / 20, -4 to +4), her grown children (duke+ 3, other ruler 2; max 4), backing at court
  and health as a consort's. No Boost Favor. Her children in the household (`hp_fav_hkid`) bring their stakes and
  are claimed for, pressed x1.2 at Pampered and x1.4 at Over-pampered, paid second at Pampered or better.
- **Pay:** the same short-pot weighting and the same income (floor + received - passed on + relation); her mother
  type passes her children their part. Her standing (`hp_kept_earned`, 0-999) moves toward twenty months of income as
  earned favor does, and shows on her kept bar (favor tier lines 100/300/700/900 = care bands 20/40/65/85). It starts
  from her kept bar, or her care bar if just grown (mid-Ordinary new, mid-Pampered for the Head).
- **Effect:** an opinion of the ruler by her level: Harsh -20, Hardship -10, Pampered +10, Over-pampered +15
  (`hp_kin_kept_poorly_opinion` / `_well_`), changed only when the level does; dropped when she stops claiming.
- **Her children:** care like a harem child's (received/need, the birthday judgement); their care starts from her
  kept level. Guardianship, focus and plots stay with the consorts' children.
- **Orphans** (no one to claim): kept bar from spending as before (`hp_kept_update_effect`, now after the claims).
- **Engine:** one claimant list per update (`hp_fav_claimants`); state claim and pay are split so kin reuse the
  consort code (`hp_favor_claim_totals_effect`, `hp_favor_pay_share_effect`, `hp_favor_pay_tidy_effect`).
- **Household tab:** Children = the ruler's children under 16; grown daughters move to the Family. The Family lists
  each grown member (by kinship) followed by her children, then the children no one mothers. Rows show the
  temperament icon beside the name, "Mother: <first name>", the care level icons (`hp_care_levels.dds`, five 64 px
  frames) before the level word, and fit the window (right column 236, details 150).
- **Also:** the favor label no longer calls a boosted consort Favorite; the favor bar runs 0-999 with bands coloured as
  the tier icons; the miscarriage toast says "The pregnancy has ended" itself (vanilla's `end_pregnancy` has no
  past-tense text).

- **Newcomers** (2026-12-31): valued the moment they join, by the last update's pot (`hp_favor_welcome_effect`), so that the tooltip has what they can expect, the
  reasons and "New to the harem" at once. Whoever joins, by any way, counts as new for a year; a concubine raised to a spouse does not.
  An heir's consorts are valued when the player takes over, if there are two or more. The tooltip's "Harem Head" follows the seat at once, though its points come with the
  next update.
- **The banner's stooped figures** (2026-12-31): whoever the game itself would show leaning on a crutch (Infirm, or Fragile Bones or Faltering Heart from 25) is always shown
  so, and sits as low as a giant (`hp_harem_stooped_trigger`).
- **The favor tooltip** (2026-12-31, user's design; `gui/shared/00_hp_favor_tooltips.gui`): on every favor icon and bar in the Harem window and on
  portraits. Current level, expected level (`hp_expected_favor`: the target with art and perfume, without the buckets, which fade), Main Reasons,
  Temporary Reasons, Children. No numbers but in debug mode and for time left, and never "claim" or "pot" in the player's texts. The words in blue
  (Main Reasons, Temporary Reasons, competition, Parent Type and its five types) are game concepts with an icon, **general** explanations of how favor
  works, not more about this consort. Blue or underlined, never both (the user). Text, spacing and colors as in the game's own tooltips: one text, green
  for what speaks for them, red for what speaks against, and the triangle after it.
  - Triangles (`@hp_impact`, `hp_impact_icons.dds`) weigh everything: one to three up or down, a diamond for level. For a reason: 0.5, 2.5 and 5
    points, 40 favor counting as a point; for the expected level a gap of 40, 150 and 300.
  - Main Reasons: what lasts, the strongest first, slight ones left out if there are more than five; then favoritism, spending, and competition (some,
    strong and fierce below 93%, 75% and 50% of what they could expect). Temporary Reasons: Boosted Favor, new arrivals, perfume, nights, gifts and events, with the time
    left (`hp_fav_boost_until`, `hp_fav_new_until`, `hp_fav_perfume_until`; the buckets by their fade).
  - Children: what they bring their mother, a pregnancy, "Parent Type: (type)", and each child with their care
    (`hp_fav_kids_list`). The standing of grown kin works the same way, without temporary reasons.

## 22p. The Old Harem (2026-12-31, user's design)

- **Two kinds of grown household members:** the Family (`hp_household_family_trigger`: every kin by blood, cousins, nieces and granddaughters too); everyone
  else is the **Old Harem** (`hp_old_harem_member_trigger`): the last ruler's consorts, the ruler's own former consorts who stayed to raise a child
  (`var:hp_old_harem_of`), and step relations.
- **The Old Harem** claims no favor, has no vote (`hp_auth_member_points`), has no bar or standing of its own, and costs a concubine's upkeep. Each brings the
  Splendor of an ordinary consort (`hp_spl_points_consort`), times what spending makes of it, on a line of its own in the Baseline (`hp_spl_old_term`).
- **Their young children:** the household's allowance (`hp_fav_kid_stake`) comes to their mother in full, outside the pot, and three quarters of it reach them
  whatever her personality (`hp_mother_type` 6, `hp_old_harem_children_effect`).
- **A childless concubine whose ruler dies** is a former concubine like any other, and kin by marriage to his family (2027-01-01, the user's; for a day she had lost
  both, `var:hp_untied_from`, which `hp_step_relations_untied_back_effect` undoes at a player's court).
- **Event `hp_old_harem.0001`**, the day after a player inherits, from a parent, a brother or anyone else (`hp_old_harem_left_behind_trigger`; asked again after
  a week, should the late ruler's court have taken longer to come over): everyone stays (the heir gains 75% of the late ruler's Splendor, `hp_spl_inherited`), only the
  widows (50%), or no one (25%, and legitimacy lost). With only widows or only concubines, the middle one isn't shown. Whoever isn't kept leaves with their
  children under 16. As it opens, each of them gets `var:hp_old_harem_of` (whose Old Harem), `var:hp_old_harem_from` (whose consort they were) and,
  if they were married to them, `var:hp_old_harem_widow` (`hp_old_harem_stay_effect`); whoever leaves loses them (`hp_old_harem_forget_effect`). So an heir who dies
  before answering leaves the question to the next one. Whose consorts they were is a word by kinship (`hp_late_kin`: father, brother, ... predecessor).
- **Mark on the Harem's side button** (`gui/hud.gui`, 2027-01-01): no Harem Keeper (from count), or no Warden with children in the household (`hp_hud_no_keeper`,
  `hp_hud_no_warden`; asked every frame, so the children are a variable kept by `calyver_harem_upkeep_update_effect`).
- **Taking them as one's own** (2027-01-01, the user's; vanilla's The Widow's Lot widened to everyone): the heir may take whoever the law of their rite lets them
  (`hp_old_harem_lawful_trigger`: Affinity, Consanguinity, Elevation; a Lustful heir ignores the first and the last for 250 Devotion each, `var:hp_old_costly`; those in the heir's own prison count). No culture or government is asked for. So a
  father's consorts only under Unrestricted Affinity, a brother's under any but Strict. "All" brings 100% of the Splendor, the only way to it along with choosing everyone.
  Choosing (`.0004`, a gallery) brings 75% and up to 25% more by the part taken of those who could be (`hp_old_harem_pick_percent`, `var:hp_old_pick_max`). Who is married and
  who becomes a concubine is settled by `hp_old_harem_assign_effect`: those who can't be a concubine first, then widows, while there is room for a spouse, each by
  `hp_old_harem_pick_order` (quality x 2.5 less age; the gallery's order too). For ten years they can't be divorced, sent to the Side Chambers or set aside
  (`var:hp_old_harem_bound` on them; not in vanilla's three divorces by approval of a house or faith head).
  The others stay in the Old Harem.
  The late ruler's consorts of the heir's own blood, mother included, count like the others where Consanguinity allows it (`var:hp_old_kin`); not chosen, they stay Family. The law is checked again on a change of rite and on the answer (`hp_old_harem_recheck_effect`). An alliance with the strongest ruling relative of the new spouses. Vanilla's `mpo_nomad_events.1091` passes over a player who was asked.
- **Every heir** adds 75% of the late ruler's Splendor to their own, event or not (`hp_favor_player_change_effect`). Their own (`hp_spl_own`) is their harem's Baseline,
  measured before the late ruler's household joins it. The dead keep no variables, so Splendor, the endowment and
  the Keeper's spending are handed to `player_heir` on the ruler's `on_death` (`hp_favor_hand_down_effect`). Whoever takes over from a ruler still alive (New Destiny, a
  switch, an abdication) gets none of it.
- **A child ruler** can have a Harem Keeper too, and an heir whose faith keeps no harems loses the late ruler's.
- **"Consort Invalid"**, the game's own message, is hidden by a filter type of its own (`common/messages/zz_hp_messages_override.txt`): the game sends it on a death too,
  with nothing to tell the two apart. "Consort Lost" (`msg_hp_consort_lost_to_faith`) comes in its place, for a change of faith or culture alone (`hp_consort_faith_on_actions.txt`).
- **A Muslim takes no free Muslim**, whatever faith she was born to: the exemption for abducted non-believers is gone. A woman recruited for a Muslim's harem keeps her faith
  until she is taken in, and converts 5-20 days later (flag `hp_converts_when_taken`, `hp_captive_converts_on_action`). The flag `abducted_non_believer` is only the events' mark of a captive now.
- **A child's Harem window** opens on the Children tab every time; the Hierarchy tab is faded until they are grown.
- **Event `.0002`**, a day after parting with a consort who has a young child of the ruler's at court (stays and raises them; goes without them; both go).
  Sending them away ends any friendship or love between them, or else leaves a grudge (`hp_old_harem_parting_effect`), and stresses them: if they were close, and if they lose
  their child and aren't callous or sadistic. Children who go along are disinherited, and half of those aged eight or more become rivals
  (`hp_old_harem_cast_out_child_effect`). Dismissing one's own former consort later does the same.
- **Who may have a harem** (`hp_may_have_harem_trigger`): the faith or culture has them (`hp_accepts_harems`), and the gender law allows the ruler's sex several consorts.
  Whoever has two all the same counts, and so do the Four Consorts' courts. Without one: no Harem window, offices, alerts or Splendor, and vanilla raises the children. An
  heir who may have none ends the late ruler's (`hp_old_harem_ends_effect`, a day after): Splendor, endowment and spending are lost, no event comes, and its consorts
  are ordinary courtiers. A ruler without a harem hands no Splendor down.
- **An heir of the other sex** who may have one is asked about the late ruler's consorts like any heir. Those let stay (`var:hp_old_harem_of`) are of the Old Harem whatever
  their sex, with their young children; the heir's consorts, kin's standing, votes and Head stay with the sex of their own harem. The parent of the ruler's own
  sex has no place in it, but can still ask for a rival to go (`.0003`).
- **Too few consorts for favor** (an heir with none or one): a household that ran on the system goes on while there are children in it (`hp_household_goes_on`, set by every
  update, handed to the heir on the ruler's death, dropped by the first update that finds no children). Care, studies, the Warden, kin's standing; no favor and no plots. A lone
  consort keeps the favor she had, and gets none if she had none. A ruler who never had such a harem is left to vanilla.
- **No inviting them back:** whoever is sent away, by an event, by Dismiss or as a dismissed concubine, gets vanilla's `cid_1010_no_invite_var` for ten years ("You banished
  them: -200" on Invite to Court), so nothing vanilla had to be overridden.
- **Event `.0003`**, 20-40 days after `.0001`: the surviving parent wants their rivals gone from the Old Harem; the vengeful, ambitious, sadistic and callous want
  them dead. The compassionate and forgiving don't ask. All three only for a player who has the Harem window, outside the Four Consorts courts (`hp_old_harem_asked_trigger`).
- **Dismiss** (`kick_from_court_interaction`, overridden by key): 50 prestige for a former concubine, 100 for a former spouse of the parent's or the ruler's; their
  children under 16 go with them, the ruler's own siblings and children too.
- Household tab: a third section, folded until opened (`hp_hh_open_old`).

## 22q. Small fixes (2027-01-01, the user's)

- **No numbers of consorts one may have:** the Harem window and the doctrines don't tell them, as no one is meant to notice there is a bound. Only a Muslim sees theirs, beside
  the spouses (`hp_spouse_limit`), and in the Teachings of the Prophet.
- **Doctrines:** every polygamy or concubinage but the forbidden kind ends with "Unlocks the Harem, if allowed by Gender Law". It is written in the game's own line for the number
  (`doctrine_spouse_parameter_multiple_spouses`, `doctrine_parameter_number_of_consorts`), which always comes last and leaves an empty bullet if it is empty.
- **Non-Marital Children:** all four doctrines are named after it in full (Favored or Equal Standing for, Legitimization or No Legitimization of).
- **Realm Celebration** is gone: monogamy has vanilla's first marriage bonus again (`marriage_event`). So is Magnificent Courts, the eunuch tradition Muslim cultures got at the start.
- **Notifications:** the mod's have filters of their own in the message settings (`hp_harem_news`, `hp_harem_news_important`, `hp_messages.txt`); only the important ones
  pause the game: a new Harem Head, a child sick or dead, a promise to keep, a regent from the harem, courtiers or family carried off. Copies of vanilla's events keep vanilla's.
- **Tolerated laws:** what they cost is no longer a modifier on the character but a law nobody sees, as the virtuous children's (`hp_tolerated_laws.txt`,
  `hp_tolerated_concubines_law_N`, `hp_tolerated_spouses_law_N`; the same numbers). Rulers only.
- **Concubine Elevation:** unreformed faiths have No Elevation (the user's; Favored before). Older saves are changed once, on a quarterly pulse.
- **Too Few Spouses** is gone entirely: no piety for it in any faith, no alert, no warning in the Harem window.
- **The Warden** can't be a consort: they aren't in the list, and one who has the post loses it.
- **Harem traditions** (`z_calyver_ritual_traditions.txt`): Polygamous gives as many spouses as one likes, Concubines as many concubines, Managed Harem both; each unlocks the
  Harem.
  - What it costs their rulers goes by the rite (`hp_polygamy_costs_trigger`, `hp_concubinage_costs_trigger`): forbidden costs what Tolerated costs anyone else, Tolerated
    nothing (the +25% Baseline Splendor stays), Lawful or Unrestricted nothing.
  - Polygamous and Concubines: where the rite holds it lawful, the culture head's fascination goes 10% faster (`hp_harem_fascination_law`, a hidden law: a
    `faith_character_modifier` would need a block for each cap variant of a doctrine, all in the tooltip). Not Managed Harem.
  - Polygamous ignores the faith's limit of spouses (`hp_ignores_faith_spouse_limit`), so its Muslims aren't held to four. Those of Managed Harem are, by
    `hp_allowed_more_spouses_trigger`, in place of `allowed_more_spouses` everywhere but in the copies of vanilla's DLC events, as a culture's number goes before the
    faith's. The Harem window counts the same way (`hp_faith_spouse_limit`).
  - Managed Harem has 25% less upkeep, added to the Keeper's (`hp_harem_upkeep_factor`), and eunuchs in the search for a Harem Keeper.
  - The AI wants no more than before where only the tradition gives concubines (3, a hegemon 5), and still one spouse unless the rite allows more.
- **Mourning** (`hp_mourning_restricts_trigger`): only a player's, and only what they start: an offer made to them, and the AI's mourners, are free.
- **Horizontal affinity** (`hp_step_relations_update_sides_effect`): the player has relations with step-siblings (Stepsister, Stepbrother), siblings' concubines (Brother's or
  Sister's Concubine), and the siblings of concubines and former spouses and the former spouses of siblings (Sister-in-law, Brother-in-law). For a marriage that lasts the
  game writes Sister-in-law itself, so there is none of ours, nor its icon. Parent's Concubine is Father's or Mother's, Child's Concubine Son's or Daughter's.
- **The character window** says "Your Father's Concubine" for "Your Courtier and Father's Concubine" (`gui/00_hp_character_relation.gui`, one small type of vanilla's
  window_character.gui; `hp_affinity_over_courtier`). The game's tooltips and lists still put the text together themselves.
- **Hidden offices** (`RELATION_COURT_POSITION`): never given on the same day as the real one, as the game lists those of one day in no fixed order. An heir takes the
  officers over all on one day, so the hidden ones are given anew the day after (`hp_office_day_unknown_effect`).
- **Reasons on event options:** vanilla's icon at the left of the option, by `reason = <flag>` (the flags are in gui/shared/event_windows.gui: `culture`, `has_cultrad`,
  `faith`, `prestige_level`, ...), `skill =` or `trait =`, not a line in its tooltip.
- **Harem Keeper** from a county up (was a duchy), with everything that comes with one: tasks, support, the Search, the alert.
  The post is open to eunuchs and to anyone of the harem's sex with at least 10 stewardship (was more than 12), never to the ruler's family or consorts
  (`hp_harem_keeper_candidate_trigger`); a relative who has it already keeps it, a Keeper who becomes a consort loses it. A eunuch has 20 aptitude for it (was 10), a relative
  none for their place in the family, and the levels begin at 15, 30, 50 and 70 (were 20, 40, 60, 80; changed again in 22r).
- **The Search:** with eunuchs at hand (Ghilman, or a tradition that has the Chief Eunuch) the first candidate is a eunuch, Average or Good, Excellent for a ruler with a
  Stewardship or Intrigue lifestyle trait or 20 in either (medium gold); without, an able steward of the harem's sex. The second is always a less able steward (minor gold).
  Without, a ruler with 20 learning can also try a eunuch, Average or Good, for half as much again (`hp_keeper_search_trial_cost`). Relatives no longer come.
- **Concubine Elevation** is the doctrine group's name now (was Concubine Mothers), with No, Favored and Any Elevation; the names no longer change with the gender that rules.
  Setting an Elevated Concubine aside costs 100 piety (was 400). When one becomes Elevated comes first in the list: the game lists a doctrine's points in the order it first
  meets their parameters anywhere, and the interaction to set one aside, read before the doctrines, named the piety one.
- **The Cynical and Lustful** may still ignore the lineal and vertical Affinity bans and the Elevation ban for 500 devotion, but the doctrines don't say so: the two traits'
  descriptions do (`localization/replace/english/hp_trait_descriptions_l_english.yml`), so vanilla's traits aren't overridden.
- **Affinity concepts:** kin by one naming, step- and -in-law, without brackets; the less plain ones are concepts of their own (`hp_step_aunts` etc.), not in the encyclopedia.
  Whoever has a concubine is a "ruler" in these texts, as "keeper" is the Harem Keeper.
- **Authority bar:** the 75 marks are the grey of weak text, the undecided's plum lighter.
- **Boosted Favor** reads "faces next to no competition" everywhere, also on the modifier. The Consorts heading names who has it, without a tooltip, and nothing when no one does.

## 22e. The Head's seat changes hands; Household sections fold (2026-12-19)

- **Custom, then contest:** custom still names the Head (the old hierarchy, now `hp_head_by_custom_trigger`). At each
  favor update the member who stands highest takes the seat from whoever holds it when she stands far enough above
  her (`hp_head_contest_effect`); who holds it against custom is kept in `var:hp_head_seat`, and
  `is_head_of_the_harem_trigger` answers by it. The one custom names takes it back once she stands level.
- **Standing on:** a consort's favor, a kinswoman's standing (`hp_kept_earned`), both 0-999; kin with none count as
  482.
- **Margins** (`hp_head_seat_margin_value`): 50 (the primary spouse rule's margin; so a concubine needs what a wife
  needs to become primary spouse), but 200 for a consort to push out a kinswoman (kin hold the seat hard). The holder's command of the harem adds half her
  effective Harem Authority (0-50). Later: set kin Heads and consort Heads apart in what they do (mother vs spouse).
- **Head's claim:** whoever heads the harem, consort or kin, claims +3 points (`hp_claim_pts_head`; a consort's
  `hp_fav_pts_head`).
- **Consort and kin at once:** none. The household's kin exclude consorts (`hp_household_member_trigger`), and a
  kinswoman who becomes a consort drops her standing (`hp_favor_clear_source_variables_effect`) and starts afresh as a
  consort, with no kinship points.
- **Who:** grown, free members of the harem (consorts of any rank, the household's grown kin who stand in it), not
  the Harem Keeper. Who counts as a member at all is still the realm's custom (kin only where custom admits them).
- **Not contested:** the Four Consorts (rank decides; China later) and a wife of the overlord's family.
- **The primary spouse** keeps her title whoever heads the harem. The Head's Place (once the Rising Star) quarrel now fires for a concubine
  closing on her too.
- **Household tab:** a triangle at each header's right folds its section (UI state: `hp_hh_fold_consorts`, `_family`, and on the Children tab `_kids`,
  `_grown`).

## 22f. General harem rules; the overlord's kin; row buttons (2026-12-21)

- **General first, Islamic flavour later:** the rules first written for Islamic realms now apply to every harem realm
  except the Four Consorts (Chinese system) and the seniority realms (dishu, mystical ancestors, ancestor-worship rites),
  which keep the author's rules. Kin are harem members (`is_active_harem_member_trigger`) and the custom order is
  Mother > Grandmother > Aunts > Elder Sisters > Primary Spouse > Secondary Spouses > Younger Sisters > Daughters.
  Aunts and sisters are no longer Islam-only in `is_eligible_harem_member_trigger`; a faith with no dominant gender
  takes kin of the harem's sex.
- **Daughters:** an unmarried grown daughter is a harem member: Head by custom only as the last fallback, but she can
  take the seat through the contest (50 over a consort), and a consort needs 200 to push her out, as for any kin.
- **The overlord's kin:** a wife of the overlord's family no longer keeps the seat out of the contest (custom still
  names her first). `hp_head_seat.0001` "A Matter of Precedence", in the harem's random events (weight 20), fires when a
  wife who is the liege's daughter or sister (full or half) lives in the harem but doesn't head it, and the Head is no
  such kin; once in 5 years. Raise her: the seat is hers and fixed for 5 years (`hp_head_seat_locked`); the old Head
  -25 opinion (decays over 10 years) and loses her lover or soulmate tie with him, or takes a grudge if she had neither.
  Keep the Head: the liege -50 (decays over 25 years) and a grudge; the opinion is lifted if the kinswoman heads the
  harem later (`hp_overlord_kin_slight_check_effect`).
- **Row buttons:** Summon to Chambers stays shown and greys out (pregnant, ill or wounded, not with you); Imprison is
  gone; Shower with Gifts sits beside Boost Favor. The Adults tab says whether a grown child of the harem's sex lives
  in the household, and if not why (married, a concubine, at another court).

## 22g. Upstream merge (calyver's main to 12f9fca1, 2026-12-21)

- Taken whole: the ranked consort rework (Grand Consort shares the High Consort effects with `IS_GC`; new AI hiring
  pyramid; family-status and rite virtue aptitude; appointment-event trigger), the Four Consorts Head order and
  seniority membership tweaks, the marriage AI's reluctance to send parents and grandparents away, the reinstatement
  rework, the decision AI tweaks, `unfilial_modifier`, the thankful-relative opinion at 3 years, game rule comments.
- Not taken: the fixes to vanilla's Keeper of the Harem (our Harem Keeper replaced it).
- Affinity doctrines taken, but set by religion alone (`calyver_set_rite_marriage_doctrines_effect`), not from the
  consanguinity doctrine: Christianity and dualism strict; Tengri, Magyar and Siberian unrestricted; Shinto, Utaki and
  Kamuy direct; every other faith vertical.
- The character window override (`gui/window_character.gui`) and its loc are removed: the Harem window covers it.

## 22h. Concubinage settings, step relations, portrait icons (2026-12-21)

- **Concubinage Type** is now Forbidden (`doctrine_concubines_0`), Tolerated or Unrestricted. The numbered tiers
  (4–130, legacy 3) are hidden and moved over by `calyver_set_rite_marriage_doctrines_effect`: 30 and up to
  Unrestricted, smaller ones by religion (never to Forbidden). The cap is technical only: game rule `hp_concubine_cap`
  (100 default, 250, 500, 999), each a doctrine variant (`doctrine_concubines_tolerated[_250|_500|_999]`, same for
  unrestricted); only the rule's variant is shown, and a rite on another variant is moved onto it.
- **By religion at start:** Forbidden for Christianity, Judaism, dualism, Jainism (polygamous faiths under the Managed
  Harem rule); Unrestricted for Islam, Confucianism, Taoism, Tengri, Magyar and Siberian faiths; Tolerated elsewhere. The
  Expanded rules give Unrestricted; Standard/Expanded Polygamy forbid concubines. Krishnaism and Jainism keep their own.
- **Tolerated penalty** (no free allowance; `hp_tolerated_concubines_N`, N = concubines, at most 20): piety
  -0.1 x N^1.5 a month, clergy and zealot opinion -3 x N (at most -30), spouse opinion -2 x N (at most -30). Refreshed
  on concubinage start and end, every month for a player, and yearly for any ruler with concubines.
- **AI:** vanilla's desire (DESIRED_CONCUBINES_PER_TIER: a duke 1, a king 2, an emperor 3) already gates every AI path,
  so the cap doesn't let the AI hoard; under Tolerated a non-Lustful AI wants one fewer
  (`hp_ai_tolerated_concubines_enough_trigger`).
- **Ecumenical Council:** debates and proposes the three settings (the rule's variant).
- **Elevated concubines** remember who raised them (`var:hp_elevated_by`), named in the Elevated and Former Elevated
  descriptions; a new keeper clears it.
- **Step relations** (scripted relations, `hp_step_relations.txt`): Stepmother or Stepfather/Stepdaughter or Stepson (four relations
  without a corresponding one, both sides set by script; Step-parent/Step-child until 2026-12-30 are converted), Parent's Concubine/Keeper's
  Child, Concubine-in-law/Keeper's Parent. Set only where a player's family is involved (marriage, concubinage, birth,
  game start, player change); they persist after the parent's death. Shown as portrait relation icons (redefined
  `disciple_relation_icon[_small]`, `gui/shared/00_hp_portrait_relations.gui`) and as the relation line of Household rows.
- **Favor on portraits:** the consort's favor tier icon beside the Guelph/Ghibelline icons (redefined
  `container_guelph_ghibelline_group_icons`, `gui/shared/00_hp_portrait_favor.gui`), using the existing tier icons.

## 22i. Spouse laws, doctrine texts, AI desire (2026-12-21)

- **Marriage:** Monogamy / Tolerated Polygamy / Lawful Polygamy (`doctrine_polygamy_tolerated*`, `doctrine_polygamy_lawful*`).
  The numbered tiers are hidden and migrated (Krishnaism's 8 to Ashtabharya, 4 by religion, larger to Lawful).
  - No number but the **Spouse Cap** game rule (`hp_spouse_cap` 10 default, 25, 50, 100) via doctrine variants.
  - An Islamic faith gets `_islam` variants capped at 4, shown only where the faith holds the Teachings of the Prophet,
    which now carry the bullet "can have up to 4 Spouses only" (`hp_four_spouses_only`).
  - Ashtabharya (`doctrine_polygamy_ashtabharya`): Krishnaism's lawful polygamy capped at 8, its own option.
  - By religion at the start: Tolerated for Judaism, Jainism, Buddhism, Shinto; Lawful for other polygamous faiths;
    concubinist faiths under the Managed/Expanded Harem rules get Tolerated; Expanded Polygamy makes all Lawful.
  - Tolerated: every spouse past the first costs piety -0.2 x m^1.5 a month, clergy and zealots -5 each (at most -60),
    spouses -5 each (at most -50) (`hp_tolerated_spouses_N`). Lawful keeps vanilla's Too Few Spouses piety.
  - AI wants (`hp_desired_spouses_value`): Lawful count 2 / duke 3 / king 4 / emperor 6 / hegemon 8; Tolerated 1 / 2 / 3 /
    4 / 5 (+1 Lustful). An AI at its number arranges no marriage for itself and refuses one offered to it.
  - The alliance problem of many marriages needs its own solution (deferred).
- **Concubinage texts:** "can have Concubines" (no number); Unrestricted shows no limit line; Tolerated lists +25% Harem
  Splendor gain, then the piety cost, then the opinion cost (clergy and zealots now at most -60).
- **AI concubine desire:** Unrestricted (the define) count 1 / duke 2 / king 4 / emperor 6 / hegemon 8; Tolerated one fewer
  unless Lustful (`hp_desired_concubines_value`, used by every AI check).
- **Divorce:** Must be Approved and Always Allowed bar taking a former spouse back as a concubine
  (`hp_no_former_spouse_concubinage`); only the Side Chambers allow it.
- **Removed:** the Consanguinity parent's-partner rule (Cynical/Lustful bullets); the Affinity doctrines cover it.
- **Affinity names:** Strict / Vertical / Lineal Affinity Taboo, No Affinity Taboo (one name in list and tooltip).
- **Step relations** use `special_guest` so a courtier shows as "Stepmother" rather than "Courtier and Stepmother".

- **Follow-up (same day):** Tolerated opinion costs uncapped (tiers to 100 concubines / 99 extra spouses); the "can have
  several" line is a parameter listed first so the costs come last. Vanilla's Too Few Spouses charge is off
  (`PIETY_LOSS_PER_MISSING_SPOUSE = 0`); `hp_too_few_spouses_N` charges it only under Lawful Polygamy/Ashtabharya
  (Dharmashastra with a spouse exempt), so Tolerated never asks for spouses. Concubine Mothers: Elevated (Any) excludes
  Legitimization; both Elevated options exclude No Legitimization; "cannot be given away" is its own point (Offer
  Concubine); Fathers/Mothers/Parents and he/she follow the player's rite. Step relations share a dark blue teardrop;
  Concubine-in-law renamed Child's Concubine; player families are rechecked yearly.

- **Second follow-up:** AI wants by rank (baron/count/duke/king/emperor/hegemon): concubines Unrestricted 1/2/4/8/15/30,
  Tolerated 0/1/2/5/9/18 (Lustful: Unrestricted); spouses Lawful 1/2/4/8/15/30, Tolerated 1/1/2/4/8/15 (Lustful: Lawful).
  Game rules AI Concubines / AI Spouses scale them x0.5 / x1 / x1.5 / x2. Spouse Cap now 100 (default) / 250 / 500 / 999.
  Dharmashastra keeps only the lowborn-spouse rule; Krishnaism uses it too. Hindus Tolerated, Krishnaism Lawful;
  Ashtabharya retired. Too Few Spouses only in an Islamic faith that allows polygamy (Teachings of the Prophet bullet).
  Groups renamed Marriage Law / Concubinage Law; Tolerated concubinage costs spouses -3 each like the clergy.

## 22j. Splendor overhaul: the skeleton (2026-12-21)

**The formula, the spending and surplus rules, the drift, the levels' rewards and "To come" are superseded by 22k.**

Agreed with the user; built as the skeleton, tasks and positions to follow.
- **Baseline and drift, as court grandeur (2026-12-22).** The stock (uncapped) drifts toward its Baseline by 10 a
  month (hp_spl_drift_rate), stopping at it. Baseline = harem term + legacy term in points (50 per unit,
  hp_spl_points), +25% for Tolerated Concubinage and +25% for Tolerated Polygamy (each of the sum, while it is
  positive), never below 0. (Replaced earnings - 2% decay, which settled at 50 x earnings: the same Baseline.)
  - **Harem term = size x condition.** Size: each consort at court by worth (1, from 0.5 to 3 by beauty, birth,
    education) + 0.5 per young child of the ruler at court. Condition (-1..1): average of consorts (Beloved 1, Favored
    0.8, Neutral 0.4, Unfavored -0.5, Forgotten -1) and those children (care: Harsh -0.6, Hardship -0.3, Ordinary 0.3,
    Pampered 0.6, Over-pampered 0.5). A large harem neglected loses in proportion to its size.
  - **Legacy term:** children (full), grandchildren (1/2), siblings and step-siblings. Harem-sex
    kin: the higher of their own standing and their spouse's; other-sex kin: their own. Standing: baron 0.5, count 1,
    duke 2, king 4, emperor 6, hegemon 8; a landless noble 0.3 per rank of their domicile (main building 1-6).
  - Household spending, the Keeper of the Harem and unplaced favor are no longer factors.
- **Levels 0-7 on one scale for every rank:** 0, 100, 250, 450, 700, 1000, 1400, 2000. Counts can't afford the top.
- **Expected:** rank base (count 100, duke 250, king 450, emperor 700, hegemon 1000) + 2 per county of the realm, as a
  level. Below it, prestige and court grandeur per level (hp_harem_splendor_below_N); above it, no flat bonus.
- **Succession:** the heir starts with half the stock. Old saves and new rulers start at the Baseline.
- **To come:** council-like tasks for the Head of the Harem and the Harem Keeper (one active each, the first of each
  available from the start: the Keeper's is the income/spending task, the Head's another), one new per level; the
  Master of Entertainments court position (level 6). Other positions undecided. Authority to be revisited.
- **Widget (2026-12-21, Baseline 2026-12-22).** The Baseline opens a breakdown laid out as vanilla's value breakdown
  (the Baseline as header, a line per source with the Splendor icon, the month's drift at the foot): the concepts
  Harem Size and Condition and Legacy (whose text names the kin by the harem's sex) have underlined values that open
  their own. Size and condition: vanilla's value breakdown of hp_spl_harem_term, whose descs name the
  parts (consorts by favor and children by care, each = its members' scores x the average worth, so they sum to size x
  condition). Legacy: as vanilla's Vassal Taxes, the ten kin who add most, top first (var list hp_spl_legacy_kin,
  refreshed monthly and when the Harem window opens), the rest as "Other Kin (n)". No formulas shown. (The engine's
  breakdown shows one layer only: nested descs are not listed, hence the hand-built tooltip.) The level markers have
  tooltips as vanilla's. The bar colours the stretch to the Baseline as vanilla's court grandeur bar does its baseline:
  green short of it (rising), red past it (falling), a divider at the Baseline and a glow at the current value; the
  expected Splendor keeps its pin under the bar.
- **Icons:** gfx/interface/icons/hp_splendor (eight-frame level strip, flat, text icon @hp_splendor_icon!) and
  modifiers/hp_splendor_{positive,negative,mixed}, built from the user's peony sheet by
  ck3tools/hp_icons/build_splendor_icons.py (interior lines traced in seams_traced.py).
- **Audit (2026-12-22).** The Splendor values read the ruler as this (prev inside their lists), never root: the Harem
  window's refresh runs them from character interactions, which have no root, so the legacy list came out empty with
  script errors. The legacy's kin are gathered once into var list hp_spl_legacy_kin_all (each kin once: a step-sibling
  who is also a sibling, a grandchild reached through two children), which hp_spl_legacy_term and the kin count read;
  a kin married to the ruler brings their own standing, not the ruler's. The Baseline measures the harem once
  (hp_spl_tolerated_multiplier; hp_spl_harem_term tests for members, not for each part's value). The overview stat's
  tooltip was a literal multi-line loc entry (unparsed) and the splendor alias lacked its loc. An heir's harem is
  measured, and its tick started, on the player change. The spending texts no longer promise Splendor.

## 22k. Splendor overhaul: the harem's worth, and what the levels bring (2026-12-22)

After a design review. Principle: the game never forces the player to work the system, but rewards it.
- **Who has Splendor** (hp_splendor_applies_trigger): players of a faith that has harems, or with two consorts or more.
  Anyone else has no Splendor, no expectations, no penalty and no widget.
- **The harem's own part, by points.** Each consort at court 30 x worth (0.5-3) x favor score; each young child 10 x
  care; each grown relative of the household 0/5/10/15/12 by how they were kept. Consorts beyond the rank's number
  (4/6/10/18/32/62, baron to hegemon) count half. Multiplied by household spending: x0.8 None, 1 Low, 1.15 Medium,
  1.3 High, 1.5 Lavish.
- **Beside it:** favor the pot could not place (up to 100), the endowment (up to 200, from before 2026-12-23: nothing adds to it now) and the legacy (up to half the
  Splendor expected of the ruler, at least 50). Tolerated Concubinage and Polygamy +25% each, as before.
- **Drift:** up to 20 a month towards the Baseline when rising, 10 when falling.
- **Succession:** a player heir takes up the whole stock and the endowment, and Splendor doesn't fall for six months
  (var hp_spl_grace).
- **Against what is expected:** each level above or below gives or costs prestige and court grandeur, up to five
  levels. The penalty below stays on purpose.
- **Rewards by level** (each level keeps those under it):

| Level | Gives | Opens |
|---|---|---|
| 0 Squalid | - | Children's Education; Household Spending |
| 1 Meagre | spouse and close family opinion +5 | - |
| 2 Modest | stress loss +10% | second effect of Keep the Peace, Maintain Decorum; beauties with looks |
| 3 Respectable | courtier opinion +5 | second effect of Cultivate Graces; first of Run the Palace Workshops; beauties found sooner; Harem Fête |
| 4 Graceful | independent ruler opinion +5 | second effect of Order the Chambers; beauties with good blood or wits; Present a Jariya |
| 5 Opulent | dynasty prestige +0.15 a month | second effect of Run the Palace Workshops, Whisper Network; beauties sooner still, and better; Lavish household spending and education |
| 6 Resplendent | prestige gain +5% | Master of Entertainments |
| 7 Legendary | dynasty prestige +0.15 more, same-faith opinion +5 | Harem Masterpiece |

- **Officers' tasks** (hp_harem_duties_tasks.txt): one active each for the Head and the Keeper, beside the tasks of
  their offices themselves (the spending on the children's education, and on the household). They are court position tasks with vanilla's buttons. An office can
  only work at one task at a time, so each officer also holds a hidden second office for these
  (hp_harem_duties_court_positions.txt, kept in step by hp_duties_sync_effect; the court tab leaves it out).
  - All can be chosen from the start, but for the one place kept. Each has two effects: the first by the officer's authority in the harem (which
    is the second office's aptitude), the second at a level of Splendor (hp_duties_refresh_effect). In the window a red
    mark on the button shows that the second still waits.
  - Strength of the first effects: by authority 60% under 20, 80% from 20, 100% from 40, 120% from 60, 140% from 80; and 10% more a
    level of Splendor past the first, for both officers (200% at most).

| Task | By authority (at 100%) | At Splendor |
|---|---|---|
| Keep the Peace (Head) | every 12 months a rivalry between consorts ends, or two become friends; the harem's events go better | 2: consorts half as likely to start plots |
| Cultivate Graces (Head) | every 6 months a consort learns Harem Graces, then +1 diplomacy or learning (up to 15) | 3: +0.15 prestige a month for each consort with Graces, up to 10 |
| Charity and Endowments (Head) | a place kept, no effects yet | |
| Run the Palace Workshops (Head; replaced Instill Grace) | capital prosperity growth +0.1 a month, for 0.04 prestige x the domain limit squared (without the holding it adds) | 3: urban taxes +20% and popular opinion baseline +8 in the capital county, by authority too (hp_workshops_capital_effect); 5: domain limit +1 |
| Maintain Decorum (Keeper; it took over Guard the Household's on 2026-12-29) | hostile schemes against you: -5 success, -5 secrecy | 2: consorts and children at court guarded too |
| Order the Chambers (Keeper) | consorts' claims move 20% of the way to their average (hp_favor_even_claims_effect); fewer events of neglect | 4: fertility +10% |
| Whisper Network (Keeper), 1 gold | every 12 months a secret from court, vassals or their courts | 5: also from foreign courts where kin or a presented jariya live |
| Select Palace Beauties (Keeper), 1 prestige and 0.1 for each consort | below | 2, 3, 4, 5 |

  - The Head has the harem's people, the Keeper its doors.
    The harem's events ask hp_duty_going_trigger beside the Grand Consort's tasks (91 places).
  - Both have four. Charity and Endowments stands where Oversee Children did (2026-12-29): only the button and its tooltip's layout, with X and Y
    where the effects will be. It can't be chosen ("Not ready yet").
  - A new Head or Keeper starts without a task.
- **The Head's office** (hp_harem_head_court_position, hp_harem_head_office_*): a court position that goes with the seat.
  The player neither appoints nor dismisses its holder; a Head who can't serve (imprisoned, incapable) leaves it empty.
- **The Children's Education** (hp_harem_head_task_education_*; back since 2026-12-29): the office's five tasks, one for each level of spending. For
  the children of the harem: +5/10/15/20% that a year of studies goes well, the same for each of them (section 22m).
  - 0.15 gold a month at Low for each child from 6 until they come of age, of the ruler's or of the household, x2, x4 and x8 above; not by authority
    (2026-12-30).
  - It adds to the Warden's aptitude (below).
  - **Tooltips** (2026-12-30): education in words, Improved, Superior, Outstanding, Unrivaled; vanilla's "No Cost" wherever there is nothing to pay (tasks without a cost too). Education without a child of age shows what one would cost instead. The levels of Harem Upkeep (the
    Keeper's, shown as "Household Spending" until then) have the same layout and words, and each of the two buttons has a small tooltip with its level.
  - It lasts while the task does (var:hp_harem_education): no Head or no task, no education and no cost. A change holds for a year from the next
    month; the same level can be taken up again meanwhile.
- **Select Palace Beauties** (hp_harem_keeper_duty_beauties, hp_splendor.0001): one of the Keeper's duties since 2026-12-29, in place of the Head's
  five. Splendor decides whom they find, and how soon (hp_task_beauties_chance, hp_beauty_qualities_effect).
  - Once in 24 months on average at a strength of 100%, 18 from Splendor 3 and 15 from 5; certain in the 36th month, the 24th and the 18th. While
    the ruler is away or at war no one is found, but the months count.
  - Below 2, anyone suitable. From 2, 25% that they have looks; from 4, 25% each for good blood and for wits; from 5, 40% for each of the
    three. Each in one form of several, by weight:
    - Looks: beauty trait 34/15/4 (ranks 1/2/3), Fecund 15, Poet 12, Harem Graces 12, Gregarious 10, Lustful 10 (from 18).
    - Blood: a noble house 40 (hp_beauty_noble_house_effect), Hale line 23/9/3, Strong 15, Pure-blooded 7, Giant 3.
    - Wits: intellect trait 22/9/2, Shrewd 20, education of rank 3 or 4 25, the skill of their education at 15 to 18 22.
  - This comes on top of what any candidate may be created with (hp_regular_jarya_genetics_effect and its like).
  - The tooltips say "a chance", without the percentages.
  - Whoever is taken in owes the Keeper nothing: no friendship, no gratitude, no word for them in the favor.
  - Cost a month: 1 prestige, and 0.1 for each consort. Nothing while no more concubines can be taken.
  - The office's aptitude is the Head's authority, as in the second office.
- **The Head's recommendations** (hp_head_recommends_effect, hp_splendor.0001 with scope:hp_by_head; the user, 2026-12-29): whatever the Head is at, 3% a
  month while there is a place for another, two years apart at least, about one in five years. Of any kind, by chance: 25% each for looks,
  good blood and wits (40% from Splendor 5).
  - Whoever is taken in, into the harem or to court, becomes the Head's friend for certain (opinion +25, +40 if the Head is the ruler's kin). Into the harem, a
    consort high in favor turns away from the Head, and while that Head keeps the seat the newcomer has 2 more claim points (kin 4) without a word of it in the
    tooltips but "Other" (var:hp_patron, hp_patron_effects.txt).
  - Passing a consort Head in favor ends it, with an even chance of a rivalry; kin don't mind. A friend, or one they recommended, who takes the seat itself (raised to
    it by the ruler or not) loses the friendship for certain, -25 opinion and 75% a rivalry, less for the forgiving, content or humble
    (`hp_seat_from_friend_effect`). Sending someone home costs a consort Head's opinion (-10), not kin's. To be tied to authority later.
- **The Grand Consort** is gone, but for the Noble Consort of the Four Consorts: the Head of the Harem has taken its place. The
  position (grand_consort_court_position) asks for can_have_four_consorts_trigger; what the events ask of it is false elsewhere.
- **Raising a consort** (harem_politics.0004, hp_raise_consort_effect): in place of making her Grand Consort, a huge gain in favor and
  +40 opinion; a spouse becomes primary spouse, and if another consort headed the harem she takes the seat, with favor enough
  to hold it. The ruler's kin are never displaced by it.
- **Recruit Concubines** is shown to every Muslim ruler who may have concubines; that there be lands of another religion is a
  requirement (hp_recruit_source_trigger). They come from anywhere in diplomatic range (three
  in four picked across all of it, the rest from the realm or beside it), and are never Muslims: they keep the faith of their land
  (hp_after_jarya_creation_effect no longer converts them), and may convert once taken in. Other rulers' own can share their faith.
- **On portraits:** a consort's favor, and nothing of their condition; a child's care level; the standing of the household's kin
  (gui/shared/00_hp_portrait_favor.gui).
- **The harem's offices** (Head of the Harem, Harem Keeper) are left out of the court tab, and are seen to in the Harem
  window alone: click the empty seat to appoint a Keeper, hover over the Keeper to replace or dismiss them. The Head's office
  still goes with the seat. gui/00_hp_court_positions.gui redefines vanilla's vbox_court_positions for it (a grid
  that collapses their cells): compare it with vanilla's after a patch. (is_shown cannot do this: a position it hides cannot be held.)
  Appointing and replacing use vanilla's own window (search, filters, sorting), beside the Harem window. It brings up the
  Court window in place of the Factions window, so the Harem window stays open over that one meanwhile (GUI variable
  hp_harem_keeper_picker) and returns to the Factions window afterwards (the watchers in gui/harem_window.gui). Dismissing
  or replacing the Keeper costs vanilla's usual 200 prestige, 25 for a landless adventurer, nothing for a merchant
  government or with vanilla's other exemptions (hp_harem_keeper_revoke_cost_value).
- **The Chief Eunuch** is vanilla's position, untouched, for the cultures vanilla gives it to.
- **Search for a Harem Keeper** (hp_search_harem_keeper_decision, hp_keeper_search.0001; also a button at the empty seat):
  once a year. Who comes: 22q.
- **Harem Fête** (hp_harem_fete_decision, hp_splendor.0002): every five years. For the family (+30 Splendor, consorts'
  favor, kin's opinion, stress), for the dignitaries (+40, powerful vassals' and allies' opinion, prestige) or for the
  spectacle (+100, court grandeur, a little stress). The Splendor goes to the stock, so it fades towards the Baseline.
- **Present a Jariya** (hp_present_jariya_interaction): a woman of the court, neither consort nor close family, to an AI
  vassal or ally; a concubine if they may take one, else a courtier. Opinion +30, +40 with Harem Graces, fading over
  some ten years; once in five years for each ruler.
- **Master of Entertainments** (hp_entertainments_court_position): duchy and up. Stress loss 2-10% and court grandeur
  1-4 by aptitude; fêtes cost a quarter less and bring half as much Splendor again. Stays if Splendor falls.
- **Names** (2026-12-30, user's choice): "Harem Head" and "Harem Keeper" in all texts of the game; "Head of the Harem" stays only in comments and here.
- **Full time** (2026-12-30): the Harem Keeper and the Warden are full time offices, so nobody has another one beside them (court_position_does_not_already_have_a_job_trigger, a vanilla trigger, copied with these two added).
- **Numbers by aptitude** (2026-12-30): texts show the range only while the office is empty, and the one number that holds once it is filled (custom_scaling_employer_modifier_description, or a customizable localization for a task).
- **Empty Warden** (2026-12-30): action_hp_no_warden, while a child lives in the household.
- **Warden** (hp_warden_court_position; "of the Children" dropped 2026-12-30): from the start since 2026-12-29 (section 22m). The bonus to children's opinion was taken out on 2026-12-30.
  - For the Warden themselves: stewardship +1, learning lifestyle experience +10%.
  - Aptitude (2026-12-31): diplomacy and learning x2.5, up to 40 each; patient, calm and compassionate +5; impatient, wrathful, callous and sadistic -15:
    95 at most. Each child under 16 of the household past the fourth takes 2.5 (`hp_warden_load`), counted up to 24 children (-50). The spending on education
    gives back up to 10/20/30/50 from Low to Lavish (`hp_warden_education_aptitude`), so 8/12/16/24 children are managed as well as 4.
  - They no longer teach children themselves. Once a year (`hp_warden_yearly`), for each orphan at court from 5 on without a guardian (neither parent but the
    ruler at court and able to teach), 50% whatever the aptitude (`hp_warden_orphan_chance`) that they appoint one from the court, the fittest for the
    child's focus with fewer than two wards (`hp_warden_guardians_effect`), never one of the ruler's consorts (2026-12-30).
  - Children without a claimant, by the household's spending (2026-12-30): None Harsh, Low Hardship, Medium Ordinary, High and Lavish Pampered (`hp_kept_level_value`).
  - Wards of a mother in a player's harem (2026-12-30, `hp_guardianship_wards_most`): 2 as in vanilla, +1/+2/+3 with an average/good/excellent Warden. She takes
    the eldest first: at a birth, a 6th birthday, a new Warden, each year, and a day after one of her wards comes of age, dies or goes. She never gives one
    up, so nothing happens when the Warden dies or goes; there are only no new ones past two. A child she has no room for has no teacher (-20 to the chance of a good year, about 0.7 levels of education by 16), keeps the
    subject vanilla gives at six, and says so in the care tooltip. AI harems: no limit, as before.
  - Whatever their task, they may bring a child's care a step nearer to Ordinary on a birthday, 20% at terrible to 40% at excellent
    (`hp_warden_even_care_effect`, 2026-12-30): Over-pampered down, Hardship and Harsh up. It was Oversee Children's; no one's opinion changes with it now.
  - Raise in Your Image (task, 2026-12-30, `hp_warden_footsteps_effect`): on each birthday from 6 to 15 every child of the household has a chance of +1 in the
    skill of the ruler's education, whatever their own focus: 10% for each level of it, 50% at level 5. Needs an education; the Warden's aptitude has no part.
    Also, on the same birthdays, 10% to take one of the ruler's personality traits (`hp_warden_likeness_effect`), whatever the aptitude or education: only a
    child who shares none with them yet, never against a trait of their own, not Lustful or Chaste, and only while the child has one trait at most, so that vanilla's
    own (9, 11, 13) bring them to three and no further. The tooltip gives no numbers and doesn't mention the limits.
  - Prepare the Heirs (task, 2026-12-30, `hp_study_heirs_value`): the chance of a good year +5 for children who may inherit, -20 for the rest of the
    household. May inherit (`hp_warden_heir_trigger`): the ruler's child, of the sex their laws favor, of the ruler's own sex under equal laws, not
    disinherited or a bastard; and always the primary heir.
  - Instill Virtue (task, 2026-12-30, `hp_warden_virtue_effect`): 10% at terrible to 30% at excellent on each birthday from 6: evenly a virtue gained (by the
    child's rite, while they have one personality trait at most) or a sin replaced by a trait that is none.
    It is vanilla's own task of the Wet Nurse (wet_nurse_instill_virtue), and the Warden has it only where vanilla unlocks her (DLC bp2 or the rite). The Warden must share the ruler's faith. With the DLC (pam) the ruler has
    spiritual fulfillment gain +5% for each child with a virtue, at court or their own, up to 20. It is a law nobody sees (hp_laws.txt), not a modifier. Vanilla's Wet Nurse has
    the same two additions, at vanilla's own chances (zzz_hp_vanilla_court_position_tasks.txt).
  - Teach the Children is gone (2026-12-30); something else is to take its place.
  - Steer Education (task, 2026-12-30, `hp_warden_steer_effect`): once a year, 30-90% by aptitude, one child of the household who needs it. Either their
    subject doesn't suit their childhood trait (those it goes against first): they take up one of the two that do, at random, and lose none of their
    points. Or whoever teaches them is poor (below 8) both in their subject and in Learning and someone fit is at court. After a new subject the second is
    looked at too. The new teacher becomes their guardian; the ruler is never replaced, and an heir whose focus is the ruler's to choose (rule) keeps it.
    So does any child whose focus the ruler has changed (`var:hp_focus_by_ruler`, 00_education_focuses.txt).
    Third effect: every child of the household has a 5% chance a year to take one of the Warden's personality traits, by the rules of Raise in Your Image;
    the ruler gets no message.
  - A guardian found by the Warden (`var:hp_warden_guardian` on the child) isn't undone by the mother. When they die or leave the court, she takes the child
    back a day later, whatever the Warden's task; if she is poor at the subject, Steer Education finds that by itself in a later year. A child without her
    is for the yearly look above.
  - Oversee Children is gone (2026-12-30), and with it its bonus to studies and the lessons in a mother's art.
- **Assist Consorts** (Court Tutor's task hp_tutor_assist_consorts, 2026-12-30): for any player, harem or not; never the AI. Greyed out without an
  adult consort of the Tutor's sex at court.
  - Once a year at most one consort at court gains (`hp_tutor_assist_effect`): 40% at terrible to 80% at excellent, times 0.5 with one consort to teach, 0.65
    with two, 0.8 with three. Those of a low education and skill are likelier to be picked (`hp_tutor_need_value`).
  - They go up a level of education, 40/30/20% from level 1/2/3, +10 for Quick, Intelligent and Genius, who alone can go from 4 to 5 (10%). Else the skill
    of their education: +3 below 10, +2 below 16, +1 below 22, nothing from there on. The ruler gets a message.
  - Consorts who are guardian to children of their own have +1/+2/+3 Learning (terrible or poor/average or good/excellent) for each, up to five, while the
    task lasts (`hp_tutor_raising_modifier`, renewed monthly). That Learning doesn't count when it is judged how much they still have to learn.
  - On the Tutor: courtier and guest opinion +10, stress gain +25%. (The game has no modifier for the opinion of one's own sex.)
- **Task tooltips:** the game goes through on_start and on_end (hidden_effect too) for the tooltip of a post nobody holds, and even `exists = this`
  is an error in the log then: leave everything but the text and set_variable out, and let on_monthly give what is timed.
  One custom_tooltip per task, with `$HP_NEXT_BULLET$` between effects. Two of them make the game show an empty name and a colon.
- **Position texts** (custom_employer_modifier_description) are put together once at start, without a player: nothing with GetPlayer in them.
- **Harem Masterpiece** (hp_harem_masterpiece_decision): once per ruler. A tapestry for a royal court (grandeur +5), a
  brooch without one (attraction +10); both prestige gain +5% and stress loss +10%.
- **Window:** the banner's Splendor widget hides while the Overview is open, which shows Splendor itself. The widget
  opens the Splendor panel: every level, and what each member of the harem brings.
- **Not built, on purpose:** Splendor for the AI's harems.

---

**The tooltip of an officer's task (2026-12-23), for these and any to come.** The task's description holds all of it, and
hp_harem_duty_tooltip (gui/harem_window.gui) shows it, so that the game's own lists don't head it with the officer's name.
- Everything it does stands under one "When started:", an effect to a bullet, the modifier's hoverable name first.
- By authority: `Name: icon +least to icon +most (based on Authority and Splendor) (now +this)`, the last part weak.
- By level of Splendor: `Name: icon +this`, and until then in weak red `(requires Splendor level N)` ($HP_DUTY_NEEDS_N$).
- By authority without numbers: a sentence, then in weak text `(Effect increases with Authority)` ($HP_DUTY_GROWS$).
- Side effects in words come last. What the task does to the officer is a section of its own, "Effect on" the office, a line to a
  modifier and no bullets, as vanilla's. Then the cost a month, then the flavor.
- on_start has hidden effects only. The numbers are written out in the text: change both together.

## 22l. Harem Authority: the shared bar (2026-12-23)

Replaces the drift of two separate holds, and with it all authority that no one held.

- **100 points, at once** (2026-12-24, no monthly drift any more; simulated, it made no difference to where authority ends up): the votes hold part of
  them (`hp_auth_votes_head`, `hp_auth_votes_keeper`), those of the undecided for no one (`hp_auth_unclaimed`), and the Head and the Keeper have the
  rest, half each but for aptitude, household spending, support and quarrels (`hp_auth_head_lead`, neither below 5 of it). All votes together hold 60 at most;
  in a harem with more, each counts for less (`hp_auth_votes_scale`). Kept in `hp_auth_head_has` and `hp_auth_keeper_has`
  (`calyver_harem_authority_weigh_effect`), weighed again whenever something in it changes.
- **An empty seat** (the user's rule, 2026-12-28) holds nothing. All that isn't votes (the base, aptitude, spending, support, quarrels) is the other
  officer's at once, and nothing ticks from one side to the other. Everyone's vote is counted again with only the one to back, at 25 less for them
  (`hp_auth_member_alone`), so most back no one unless they really like them. Filling the seat counts everything afresh with both. With the window open it happens
  at once, otherwise the next day (`calyver_harem_authority_seats_changed_effect`).
- **Aptitude** (2026-12-24, in place of Standing): both offices have a real one, 0 to 100 in the game's five levels, and each level one officer has
  over the other is worth 5 (20 at most). Head (`hp_harem_head_aptitude_value`): diplomacy and intrigue up to 50, place in the family,
  favor (kin: the ruler's opinion) up to 25, 5 for the heir's parent, traits. Keeper (`hp_harem_keeper_aptitude_value`): stewardship and
  intrigue, 20 for a eunuch, traits (numbers: 22r); no longer measured against the Head's.
  Place in the family (`hp_officer_place_value`, shown by name, as Mother or Primary Spouse): mother or grandmother 25; primary spouse, a spouse of the overlord's family, sister, aunt or
  daughter 20; any other 10. The tasks still go by authority.
- **Household spending** gives the Keeper 2 a level: Low 2, Medium 4, High 6, Lavish 8.
- **Backing** (`calyver_harem_authority_backing_effect`, `hp_auth_backing`), as votes since 2026-12-24: everyone with a vote gives a fixed amount of
  authority, all of it, to one side or to neither. Beloved 6, Favorite 4, Neutral 2, Unfavored 1, Forgotten none; each grown relative in the
  household 2, the ruler's mother too. No children. For each voter the Head and the Keeper each come to a total, and whoever
  leads by more than 10 has the vote:

  | | Head | Keeper |
  |---|---|---|
  | The voter's opinion of them | 1 a point | 1 a point |
  | Close family, extended family | 25, 15 | 25, 15 |
  | Has a strong hook on the voter, a weak one | 30, 15 | 30, 15 |
  | The ruler won the voter over to them, for 3 years | 25 | 25 |
  | Backs them of their own accord, the ruler's support left out (the same person, not the seat) | 10 | 10 |
  | The ruler supports them | the voter's opinion of the ruler x 0.15, from -15 to 15 | the same |
  | A Beloved consort wants the Head's place | -30 | |
  | A Favorite does | -10 | |

  The 10 used to go to whoever they already voted for, so support left behind the votes it had won. Since 2026-12-28 each voter's own side
  (`hp_auth_settled`) is counted without support and kept apart from their vote: supporting one, then the other, then no one ends where it began.

  Wanting the Head's place: twice as much if ambitious, half as much again if arrogant, not at all if content or humble (`hp_auth_member_rivalry_temper`), nor
  for a friend, lover or relative of the Head; half against a Head who is kin. Friends and rivals otherwise count through opinion alone. Counted monthly,
  when a seat changes hands, after a quarrel, when the ruler's support starts or ends, and on opening the window if older than five days;
  never while it draws. Simulated over ten years with the likes and characters of two real harems: small and medium harems stay even, one with many
  Beloved and Favorites leans to the Keeper.
- **Winning someone over** (`calyver_harem_authority_win_over_effect`, the user's idea, 2026-12-24): only the undecided, by the Win Over interaction or the
  gold and blue buttons beside their names in the list of the undecided. 25 toward the Head or the Keeper for 3 years, about the person and not the
  seat, once at a time (again at once if that officer is replaced); a falling-out still outweighs it. Costs 25 prestige for each point of authority their vote is worth (25 Unfavored, 150
  Beloved). It takes both a Head and a Keeper: with a seat empty both buttons are faded. They think 10 less of the ruler, fading over five years, and gain 48 favor ("noticeable"; kin 48 of their standing, or 5 of the care bar).
- **What authority brings, or costs** (one effect each and, since 2026-12-28 at the user's word, below nothing too). An officer with 25 (`hp_auth_neutral`)
  changes nothing; every 10 above or below count:

  | | For 10 | At 5 | At 25 | At 50 | At 75 | At 95 |
  |---|---|---|---|---|---|---|
  | Head: Splendor Baseline | 4% | -8% | 0 | +10% | +20% | +28% |
  | Keeper: Household cost | 6% | +12% | 0 | -15% | -30% | -42% |

  Leading brings nothing by itself any more. An empty seat has no effect, and with it 50 of the other's counts at most.
- **Too much authority** (`hp_auth_abuse`; the user's rules, 2026-12-28): from 75 of an officer's own authority, and stronger from 90, in two fixed steps. Not with
  the other seat empty.

  | | From 75 | From 90 |
  |---|---|---|
  | Everyone but the officer and their strongest supporters gets less from the pot | -10% ("reduced") | -20% ("majorly reduced") |
  | Favoritism: the Head gets more of it, never more than the others lose | +50% ("significant boost") | +100% ("great boost") |
  | Tight Purse: the Keeper skims all of it, and makes a little gold of it; the ruler saves none | 0.25 a month | 0.5 a month |
  | Everyone in the harem, strongest supporters too, thinks less of the officer | 1 a month, to -20 | 2 a month, to -40 |

  Short marks on the bar show 75 (white) and 90 (red) on either side; nothing marks its middle. The strongest supporters (`hp_auth_circle`) are a third of those who back them, 1 to 6. What the Head doesn't get is gone. Opinion comes back by 0.5 a month. Boost
  Favor and a favored mother's claim for her children are left alone.
- **Attitude** between the two is not coming (the user, 2026-12-28): only how likely quarrels are goes by it, unseen. Corruption is still to come.
- **Debug** (`hp_debug_authority_interaction`, on yourself): moves 10 or 30 between the two until reset (`hp_auth_debug`), or starts a quarrel, a complaint, Supper for Two or An Unlocked Door.
- **Support** (`hp_auth_support`): the buttons at the ends of the bar, lit in the side's color while on, are two court position tasks
  (`hp_harem_support_head_task`, `hp_harem_support_keeper_task`) of a third hidden office the Keeper holds while both seats are filled
  (`hp_harem_support_court_position`). The game takes the prestige (1 a month) and shows it at once, and only one of the two can be on. 5 for
  that side, the votes lean by each voter's opinion of the ruler (above), opinion +10 of the one and -10 of the other. No cooldown. It ends when either
  seat empties; a new Keeper goes on with it.
- **When an office changes hands** the game goes on with its last task by itself. All the officers' tasks follow: what the mod notes of them is kept
  for 40 days, and each task makes its own note good every month (`hp_duty_keep_effect` and its like). The window lights buttons by the game's
  own state.
- **Names of the hidden offices:** Household Overseer (Head), Chamberlain and Go-Between (Keeper). The game lists every office someone
  holds ("Your Harem Keeper, ..."); the vanilla text `RELATION_COURT_POSITION` is overridden to leave these out (user's word, 2026-12-24), which
  works while the game lists the real office last. One office runs one task at a time, and only
  tasks refresh the ruler's income at once, so they can't be merged.
- **Rulings** (`hp_auth_rulings`): 4 for the winner, less by 0.1 a month whatever it came from, 12 at most either way. Left to them, one side
  wins 3: evens, and 2.5% more for each point that backing, aptitude and spending give it (10 to 90%).
- **Whom a quarrel is about** (`scope:hp_third`; not in The Head's Place): an adult who backs neither. +25 toward the winner and -20 toward the loser,
  fading over five years, 35% to become the winner's friend and 20% the loser's rival.
- **The Head away** (`hp_auth_head_away`): ill, wounded, or travelling without the ruler. The seat is kept; whoever the window shows as the Head has it.
- **Costs in the window** (2026-12-29): below the Keeper, gold and prestige a month together: Harem Upkeep and every task under way of the two officers and the
  support (`hp_harem_costs_gold`, `hp_harem_costs_prestige`); hovering it lists each, and Harem Upkeep there its own breakdown. Without a Keeper spending is None at once
  (`calyver_harem_spending_level`), and its year-long lock ends with them.
- **The hidden offices** are taken away by script whenever their holder leaves (`hp_offices_leave_effect`), so the game doesn't announce them, and always given
  after the real one, or "Your Harem Keeper, and" shows.
- **Quarrels and scenes built** (2026-12-28): ten quarrels (`.1001` to `.1010`) and four scenes that come by themselves (`.1011` to `.1014`, `calyver_harem_scenes_check_effect`), listed in `harem-authority-events.md`. After a complaint the ruler can end the leader's favoritism or skimming
  for a year (`hp_auth_abuse_paused_head`, `_keeper`: `hp_auth_abuse_*` reads 0).
- **Quarrels:** 5% a month, 10% if contested or the Head is away, 10 more for rivals; half as likely while each thinks 25 or more of the other, a fifth from 50 or for friends (hidden). None while the ruler travels or is imprisoned. The planned ones,
  and how all of them are to be written: `harem-authority-events.md`.
- **Tasks:** each wins over someone in the harem (+20 opinion of the officer, one in four becomes their friend) and turns someone away (-15, one in
  ten becomes their rival), both fading over five years (`hp_task_wins_over_effect`, `hp_task_turns_away_effect`). Children under ten are left out.

  | Task | Wins over | Turns away |
  |---|---|---|
  | Keep the Peace | the two consorts | |
  | Cultivate Graces | the consort taught | her rivals in the harem |
  | A recommendation of the Head's (no task) | whoever is taken in | one of the six highest in favor |
  | Order the Chambers, every 10 to 4 months | a consort low in favor | one of the six highest in favor |
  | Maintain Decorum, every 10 to 4 months | a mother or one of the family | a consort with a lover or a hostile scheme |
  | Whisper Network | 3 authority for each secret | whoever at court had it |
  | Palace Workshops | | |

- **Tooltips:** short tables, a name and a number. The bar: "Effects from Power Balance", only effects, a bullet each, no holders and no headings (the user, 2026-12-28). The Head's and the Keeper's names (blue,
  underlined): the base, backing, aptitude, household spending, support and recent quarrels, which add up to what they hold, and the portraits of their six
  biggest backers with what each gives. "X more" and "X undecided" list the others. A name shows the character; the number shows what the Head and the Keeper each come to with them, row by row, and the opinion there what makes it (for the undecided too, whose number is what they would give). The officer's title shows their court position. The duties are registered with the real office as well as the hidden one, so that vanilla's tooltip lists every task wherever it is shown; the window's panels pick theirs by place in that list. Names of those whose portraits can be seen are plain. The decay of quarrels is in weak text after the row's name. The numbers are for building it; later more abstract.
- **As before:** 75 can't be married off (50 until 2026-12-28), 65 (75 until 2026-12-24) takes a child heir's regency; the bar's tooltip says who it would be, or that normal regent succession is followed.
- **Dismissing a Keeper** costs the usual price (200 prestige) once up to 55 authority, twice from 70, three times from 85, four at 100 (the user, 2026-12-28). No lock at 75 any more.
- **Bar:** gold for the Head, slate blue for the Keeper, flowing without a line into a lighter shade for what the votes give each, and plum between them what the undecided hold. No text on it.
- **The quarrels' texts** are plain and short: what happened, what each says, who was caught in it. Changes of authority carry its icon.
- **Next:** events with a third person; who leads shapes the harem. No new interaction for this.
- **Ideas not built:** the favorites as a third party; steadier kin and livelier consort Heads; the patron's
  boost by authority.

## 22m. The studies of a player's household (2026-12-29)

The user's vision: left alone, the harem raises poor scholars, often in subjects of little use, and the ruler steers them by household decisions and
not child by child. Vanilla's education stays as it is for everyone else, and for AI harems.

- **Who:** every child of a player's household from 6 to 15, under any Harem Education rule (the rule only decides who picks guardians and focus)
  (`hp_study_pupil_trigger`). Other children at court are vanilla's.
- **How:** each birthday judges the year. A good one is worth 2 points on vanilla's scale (rank 2 from 8, 3 from 13, 4 from 18), kept as `var:hp_study`.
  Two days after the birthday vanilla's own points are set to it, which wipes out vanilla's roll; a week before the next one whatever vanilla's
  events have given is taken over. At 16 vanilla reads the points and gives the trait. No vanilla effect is overridden.
- **The chance of a good year** (5 to 95%): 46, and

  | What | Points |
  |---|---|
  | Teacher (guardian, else a parent at court) | 2.5 × (skill taught − 13) + 1.5 × (Learning − 7); Genius +10, Intelligent +7, Quick or Shrewd +4, the same down for the slow; Storytellers +5; −20 to +20. No teacher: −20 |
  | Subject | suits their childhood trait +8, clashes −12 |
  | Own intellect trait (vanilla counts it too) | Genius +12, Intelligent +8, Quick or Shrewd +5; −12, −8, −5 for the slow |
  | Spending on education | +5 a level; every child has the same of it, and nothing of it is lost on the way |
  | Care | section 12's table; Tutored +10, Tutors Dismissed −10; Bribe the Tutor −15 |
  | Mother's friends at court who know the subject better | +3 each, 1 to 3 by her Diplomacy |

- **Default D ("unpredictable"), the user's choice:** average rank 1.9 with a middling mother, 1.4 with a poor one, 2.6 with a great one. Spending adds up
  with the mother: High brings the middling to about 2.4 (vanilla's average), Lavish and a great mother to about 3.5.
- **Rank 5** (changed 2026-12-30): half of the rank 4 children reach it if at least five of their years of study were spent under Lavish
  (`var:hp_study_lavish`), however those years went and whatever is spent when they come of age. Without them a perfect score is still rank 4. Three days
  after the 16th birthday, with a message (`hp_children_rank_5_effect`).
- Spending gives no yearly skill points any more.
- **Court Tutor and Warden are fully separate** (the user's word) at the court of a player with a harem. The Tutor keeps the adults: Improve Others and
  languages for the ruler. Everything vanilla's Tutor does for children is the Warden's alone: guardians for those without one, and lessons (Educate Children is hidden for the Tutor,
  `court_tutor_teach_kids`). The 2 to 4 points vanilla gives at 16 with a Tutor at court are taken off beforehand (2 or 3, `hp_study_without_tutor_effect`).
  The Tutor's description says so (`localization/replace/english/hp_court_tutor_l_english.yml`; vanilla's own words without a harem).
- **No Have Child Study Language** for a player with a harem, from anyone (`make_child_learn_language_interaction` by key: vanilla's, with one line in
  `is_shown`). Children are born with their own culture's language, nearly always their father's, and in vanilla may pick up their mother's from six on
  (`childhood.2300`, `childhood.2100`). In a player's household they learn the language of each parent at court on the 6th birthday, for certain
  (`hp_care_mother_tongue_effect`; older children on their next birthday).
- **The focus is closed before six too** (`hp_harem_focus_locked_trigger`); open for a moment on the 6th birthday, for vanilla's
  default. It covers every child of a player's household, those whose mother is dead or gone and kin included (`hp_harem_focus_household_trigger`).
- **A child's care icon and word follow the bar** (this year so far, `hp_care_level_shown_value`), and so does the level in force with its health modifier
  (`hp_care_follow_bar_effect`, on the monthly favor update; for a child no one claims for, by the kept bar). Studies, conditions, mortality and Weak
  are still judged once a year, by the whole year. When the Warden or the ruler eased the judgement, the bar stands as many steps (22 points each)
  nearer to Ordinary for the year (`var:hp_care_eased`). Ordinary has a modifier without effects (`hp_care_ordinary_childhood_modifier`, players only).
- The ruler's brothers and sisters under 16 are among the Young Children, after the ruler's own (Children tab, section 22c).
- **The Warden** can be appointed from the start, with any rank, and no longer from Splendor 4. The rest of the office waits for the user's rework.
- **No Wet Nurse** for a player with a harem: `wet_nurse_court_position_unlocked_trigger` hides both the position and the choice in Recruit for a Court
  Position. One in office is let go on the next monthly tick, without a loss of opinion. No one takes over her work (the user's word).
- **Performance:** two looks a year at each child, none in between.
- **Debug:** Test: Judge a Year of Studies.
- **Still open:** two more policies on what they learn (the user has plans), raising one child oneself, the Warden's rework.

## 22r. Harem Keeper's aptitude and the search, proposals on one day (2027-01-01, the user's)

- **Aptitude:** 1 + stewardship x2 (50 at most, at 25) + intrigue x1 (20 at most) + 20 for a eunuch + traits as before. Levels at 20 / 35 / 50 / 60 (were 15 / 30 /
  50 / 70). Without traits: 13/5 Poor, 16/8 Average, 20/10 Good, 24/12 Excellent; a eunuch with 14/11 Excellent. Years of service no longer count
  (`hp_auth_keeper_seasoning` is gone; `hp_auth_keeper_months` stays, for the year without favoritism).
- **The search** (`hp_keeper_search_effects.txt`): skills were rolled as if traits didn't add to them, so stewards came with up to 24. Now an excellent eunuch has
  about 14-17 stewardship and 5-12 intrigue, a good or average one 5-13 and up to 12, an able steward 15-20, a modest one 13-14. No one with 20 in either skill is
  taken from the pool. One in four is a monk or nun where the faith has them (`devoted`). What only some rulers can do is the first option.
- **Find Spouse:** the -30 for each spouse one has already also counts everyone proposed to with it and yet to answer (`hp_courting_note_effect`, a variable list on the
  player; `var:hp_courted_after` keeps the number they were asked under, should the game judge again when the answer comes). Vanilla's Arrange Marriage isn't
  counted: its `on_send` can only be reached by overriding it.
- **New to the harem** lasts two years (was one).
- **The search, second pass (2027-01-01):** no one it brings has less than 10 stewardship, eunuchs included; an excellent eunuch has 13-16, an ordinary one 10-13, an able
  steward 15-19, a modest one 11-13. The skills are set at one go instead of step by step. The description and the figures follow the order of the options.
- **Traditions:** the game lists a tradition's points in the order it first met the names of its parameters in any file, so the `hp_` parameters of Polygamous, Concubines
  and Managed Harem are only texts now, named nowhere but in the traditions; everything else asks `has_cultural_tradition`.
- **Words:** Step Mother, Step Sister and so on, in two words with capitals. A ruler's half brothers and sisters are called that in the Harem window.
- **Harem window:** the empty Head's seat, the empty Keeper's seat and both names show the office's own tooltip (`hp_harem_office_tooltip`).
- **After two reviews (Opus and Sol, 2027-01-01):**
  - AI rulers whose rite forbids concubines and whose culture gives them want the Tolerated number, and no more than 3 (5 in a hegemony) after the AI Concubines rule; they
    wanted more than under a Tolerated rite before.
  - The search's modest steward is Poor by skill, but their traits may make more of them, as in vanilla's search for a physician (the user's word).
  - Managed Harem unlocks the Harem in one line only. The game writes a line for each of its two numbers; they are 1000, by which the texts know it, and the second tells of
    the eunuchs in the search instead. The lines on a rite that forbids it name the doctrines (Monogamous, Forbidden, Tolerated).
  - Relations also from the concubine's side: whoever has or had a parent as a concubine is a Step Father or Step Mother, their children step siblings, whoever has or had a
    sibling as one a Brother- or Sister-in-law. A player's consorts' children by others are the player's Step Daughters and Step Sons.
  - The character window leaves a regent's title to the game and adds "and Ward" or "and Guardian".
  - Two players who propose to the same person keep a count each (`var:hp_courted_by`). A proposal to someone an AI answers for is counted for 15 days at most.
  - The mourning checks on whoever is taken or offered are gone: only players are bound, and only by what they start. Random harem events still wait while the ruler mourns.
  - The copied vanilla events that marry a nomad's widow or offer a match (`mpo_nomad_events.1091`, `grand_ambitions.0170`) hold Muslims to four wives too.
  - What Tolerated costs is looked at when a ruler's faith, rite or culture changes (`hp_tolerated_costs_conversion`), not only at the next pulse.
  - The search replaces a Keeper appointed while its event was open. Its fit raises intrigue to its bound first, then stewardship, so the skills stay in their ranges.
  - Step siblings are named on the day a player's parent marries or takes a concubine.
  - Lustful and Cynical say which Affinity they ignore: lineal and vertical, never horizontal.
  - Open: whether a task under way survives the hidden office being given anew (after a succession, once in older saves); +25% Splendor of the Tolerated doctrines where a
    tradition waives their costs (the user's decision); 16 relation icons per portrait on screen next to vanilla's 10.

## 23. Implementation notes

- **Overrides needed:**
  - vanilla education focuses (5 entries);
  - the guardian interactions (Offer Ward, Offer Guardianship, Remove Guardian) for the is_shown checks;
  - the grant-title interaction(s).
  Prefer a key-level override in a `zz_` file where the database allows it; note each in the compatch list.
- **Performance:** *r* is computed once per ruler; claims need one pass to store and one to pay. This is far lighter
  than the current formula's "count the other consorts" checks, which run for every consort against every consort.
- **Save migration:**
  - Earned = current `var:favor`; buckets = 0.
  - Strip the lifelong upbringing modifiers.
  - Adult children at court stop counting upkeep.
- **Simulator:** `%TEMP%/hp/newmodel.py` holds the pot/claim sketch. Extend it with fulfilment, buckets and children
  before writing script.

Debug (2026-12-23): Change Favor or Care (`hp_debug_household_interaction`, debug mode, on a consort, a household kinsman or a child)
replaces seven debug decisions. One signed value moves favor, standing or care a level or a part of one, and it gives or clears
conditions. Outside the Four Consorts' realms harem_politics.0001 raises a former consort as 0004 does (or gives favor), and 0002 and
the scenes that wanted a Grand Consort work without one or take the Head of the Harem.

## 22s. Lustful, kin by marriage, Forgive Consort (2027-01-01, the user's)

- **Lustful alone** (no longer Cynical) ignore Affinity, all three kinds now, and Elevation, for Devotion (`calyver_affinity_not_waived_trigger`, `hp_kin_partner_costs_trigger`).
- **Ten years with kin by marriage:** a player who marries or takes any Affinity relation can't divorce them, send them to the Side Chambers or set them aside for ten
  years (`hp_affinity_bond_effect`, `var:hp_old_harem_bound`), told beforehand with the Devotion (`hp_kin_partner_told_effect`). So taking someone of the Old Harem later is
  no way around the event.
- **Forgive Consort** (`hp_forgive_consort_interaction`), a player's own, for a consort in their prison: favor and opinion, or terms instead of the opinion: Apologize, Answer
  to the Harem Head, Keep Under Watch (needs a Harem Keeper), Demote, Gain a Hook. Negotiate Release isn't hidden: that would take overriding vanilla's whole interaction.
  Each term costs 15 opinion, and Demote has an even chance of a grudge.
- **Confined to Their Chambers** (`hp_confine_effect`, a year) instead of house arrest in six events: harem_politics.0003, .0005, .0014, .0019, .0027 and consort_events.0040.
  Prison stays for poison and a lost child (.0021, .0023), spying (.0033) and the harem plots.
- **After Sol's review** (the same day): a child sent away is Disinherited only if of the ruler's own dynasty; an ex's children by someone else go with them in any case; a concubine
  on the council with a young child is asked about like a divorced spouse; a woman marries the late ruler's consorts matrilineally; cards in the gallery say what someone
  chosen becomes. Left as they are: no event where only prisoners or blood relatives were left; a conversion to a laxer rite adds no one to an open gallery.
- **The user's corrections** (the same day): On Tight Watch costs only Hostile Scheme potential, and is a line of its own in the favor tooltip (`hp_why_watch`, until
  `var:hp_fav_watch_until`). Prison costs a consort significant favor however they got there (`hp_consort_imprisoned` on `on_imprison`); our own events that took it
  already set the flag `hp_prison_favor_taken`. Demote ends friendship and love. An ex who is pregnant by the ruler is asked about too (`hp_old_harem_expects_child_trigger`):
  they stay and raise the child, or it is born elsewhere, an heir like any other. "Take them all" needs Khans of the Steppe; choosing by hand doesn't, and is then there
  for a single one too. Where there are several, the succession event speaks of them in the third person, and nothing in it treats them as property.

## 22t. Without a DLC (2027-01-01, Sol's and Claude's reviews)

- The mod works without any DLC. What depends on one is missing, not broken; a system that would break is hidden and not worked around (the user's rule).
- `has_royal_court` is true for any king, DLC or not: ask for the DLC too. So the Masterpiece is the brooch without `court_artifacts`, the fete gives no Court Grandeur, and
  Splendor's texts leave it out (also below king, where there is no royal court).
- An art whose posts need a DLC doesn't name them without it (`hp_art_*_suits`): swordplay, board games, verse, storytelling.
- Garlic is harvested without Legends of the Dead too: smallpox is in the base game. harem_politics.0006 blames the Warden where there is no Tutor.
- Left: the osmanthus soup (harem_politics.0051) can't be made safer by a Food Taster without Royal Court; it can be refused.

## 22u. The twelfth round (2027-01-01, the user's)

- Sending the ruler's mother's rivals away gives minor dread (10), killing them major dread (30) (`hp_old_harem.0003`).
- Taking the late ruler's consorts: each of "take" and "pick" is two options, one with the faith's icon and one with the
  Lustful trait's, by `hp_old_harem_0001_take_costly_trigger`; only one of them is ever shown. "Pick" needs several people.
- A player's harem has favor whomever the ruler is attracted to (`calyver_has_favor_harem_trigger`, `hp_harem_sole_consort`).
  It used to need two consorts of a gender they are attracted to, so inherited consorts had no favor bars.
- Kin by marriage and by concubinage come before the court position ("Your Half Sister, Step Daughter and Personal
  Physician"): RELATION_COURT_POSITION writes them itself (`hp_affinity_before_office_trigger`). The engine lists court
  positions newest first and scripted relations last; where the line can't be rebuilt with certainty (two court positions,
  a councillor, several relations) the game's own order stays.
- Without Royal Court the soup of `harem_politics` is never poisoned (there is no Master Cook to hold responsible). No second posts
  for swordplay, board games and poetry: a missing feature, not a broken one.
- `marriage_interaction_on_accept_effect` saves `scope:puppet_or_actor` itself when an event calls it (Bride Show and others didn't).
- The same order where they are a vassal ("Your Step Daughter and Vassal"): in the character window by HP_CHARACTER_AFFINITY, which now also takes vassals, councillors and kin by blood; the game's VASSAL text is given no character, so other lists keep the game's order unless the vassal has a court position.

## 22v. Starting values of Affinity and divorce (2027-01-01, the user's)

- Affinity by faith (`calyver_rite_affinity_by_faith_effect`) and the Side Chambers divorce (`calyver_rite_revocable_divorce_by_faith_trigger`) as in
  `docs/doctrine-starting-values.md`. Saves are brought over once (`hp_doctrine_history_effect`, quarterly pulse).
- "Unreformed" is asked by `has_doctrine_parameter = unreformed`: the West African faiths have an unreformed doctrine of their own, and had kept Favored Elevation.
- Marriage and concubinage by faith: `calyver_rite_polygamy_lawful_by_faith_trigger`, `calyver_rite_polygamy_tolerated_by_faith_trigger`,
  `calyver_rite_concubines_*_trigger`. They come under the polygamy game rule; the concubinage one is gone. A faith that isn't named is Tolerated (it was Lawful). Saves: `hp_doctrine_marriage_history_effect`.
- The rabbis' ban (jewish_events.0001) ends several wives only, not concubines; its texts about concubines are retired.

## 22w. Abstemious AI rulers, customs, dressing (2027-01-02, the user's)

- `hp_ai_abstemious_trigger`: an AI who is Zealous, or Chaste or Content and not Lustful, wants one spouse and no concubine where more cost them
  (`hp_polygamy_costs_trigger`, `hp_concubinage_costs_trigger`). Lustful beats Content, Zealous beats Lustful. In the 1084 save: 11,484 consorts wanted before, 11,052 after.
- An AI whose culture alone gives polygamy wants the Tolerated number, at most 4 (it wanted one).
- The Ethiopian culture has the Polygamous tradition; Norse and Slavs Equal Standing, Jains No Legitimization. Saves: `hp_doctrine_custom_history_effect`.
- Dress by Favor, from Sol's review: a forgotten spouse in Muslim clothes no longer falls back to the bedchamber gown (`hp_clothes_by_favor.txt`); Japanese and later
  Byzantine clothes show the royal and imperial levels; the beggar dress steps aside for nightgowns, armor and the physician's, musician's and jester's clothes;
  1.21.2's Japanese branch in `portrait_low_nobles_trigger`. Hats from the keeper's culture, and vanilla clothes at another ruler's court, are meant.
- Players are expected to use EPE and CFP, and nothing of ours may undo theirs. The only keys shared with them are the eight portrait level triggers: EPE changes five,
  and with EPE loaded (`hp_epe_is_loaded_trigger`) ours follow its rules for everyone who isn't dressing by favor. After an EPE or game update, run
  `ck3tools/hp_fabrics/epe_triggers.py` (`--write` rebuilds the EPE branches) and `conflicts.py`. Chinese clothes are left as vanilla has them.
- Indian royalty and emperors, rulers and consorts alike, have fabrics of their own on vanilla's dresses. The `clothes` gene can't be added to without replacing its whole
  file, as EPE and CFP do. So a gene of our own (`hp_rank_fabric`) sets a tag, and the four vanilla dresses, overridden by key in `accessories/zzz_hp_indian_clothes.txt`,
  change their fabric by it. For another culture: a variation, entities on vanilla's meshes, the accessories by key, and a group like `hp_indian_fabrics`.

## 22x. Care by points (2027-01-01, the user's)

Why: care came out of the favor pot, so spending alone decided it (a harem of ten: 81% Neglected at None, 81% Spoiled at Lavish).

Each child has a **target** of 0 to 100 (`hp_care_set_target_effect`), and the bar closes 5% of the gap a month (`hp_care_move_effect`, on the favor update). Nothing resets on
birthdays: a birthday judges where the bar stands. Bands: Neglected below 20, Overlooked below 40, Ordinary below 65, Cherished below 85, Spoiled above.

| Part | Points |
|---|---|
| Spending, None to Lavish | 34 / 43 / 52 / 60 / 68 |
| Nature | Nurturing +18, Balanced 0, Self-serving -12, Neglectful -24, Kingmaker +18 heirs / -15 others, Strict (Diligent, Stubborn) -8, Protective (Paranoid, Craven) +8, Indulgent (Gluttonous, Lazy) +25 |
| The parent's favor (kin: standing; Old Harem: none) | -10 / -5 / 0 / +6 / +12 |
| The parent's Stewardship | half a point a level from 8, -4 to +8 |
| No parent there (dead, gone, in prison) | -8 instead of the three above |
| The Warden, by the target so far | 4 / 8 / 12 / 16 / 20 by aptitude up from Neglected (to 30 at most) and down from Spoiled (to 75 at least), 2 / 4 / 6 / 8 / 10 up from Overlooked (to 45) |
| A starved nursery (plot) | -30 for its year |

- The first nature that fits: Kingmaker, Neglectful, Self-serving, Nurturing, Protective, Strict, Indulgent. No nature has a limit of its own (the user's; a limit as the Kingmaker's
  specialty is to be discussed, as are second effects of the natures).
- The favor side is untouched: what a mother claims for her children, passes on or keeps still moves her own favor (section 6), and the three new natures do there as Balanced does.
- The Warden's push goes by the target, not by the bar, or a child lifted over a line would lose the push and slide back.
- The ruler's visit and the room By the Children still bring care a step nearer to Ordinary on a birthday; from there the bar slides on.
- A child starts where they are heading; one who loses or finds a parent goes on from where they stand (`hp_kept_bar` for those without, `hp_care_bar` for the rest).
- AI harems: by the mother's tier once a year, as before.
- Checks: `ck3tools/hp_checks/care_values.py` interprets the script values against this table.
