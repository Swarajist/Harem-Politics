# Build contracts for the favor redesign

Read `docs/favor-redesign-spec.md` first: it is the plan. This file fixes the names and interfaces that the
parallel builders share, so their pieces fit together. If a contract is missing something you need, define it in
your own files with an `hp_` name and list it in your final report. Never rename or redefine anything owned by
another part.

## Conventions (all files)

- CK3 1.21.1 script. Vanilla reference: `G:\Games\Crusader Kings 3\game` (the user's playing copy).
- Every text file is **UTF-8 with BOM and CRLF line endings**, like the rest of the repo. Write new files the same
  way; when editing existing files, keep both intact (Python with `newline=''`, or the Edit tool).
- New keys use the `hp_` prefix (older mod code uses `calyver_`; keep existing names as they are).
- Comments: short, plain, saying what the block is for, like the existing files (see
  `common/scripted_effects/calyver_child_care_effects.txt`).
- English localization only (`localization/english/`). Each part writes its **own** new loc file named below.
- **Never launch CK3.** Static checks only: brace balance, every referenced key defined (grep), loc key for every
  modifier, event, interaction, game rule, decision, and custom tooltip.
- **Do not commit.** The coordinator commits.
- Don't touch files owned by another part. If you must change a shared file not listed as yours, report it instead.

## Who owns what

| Part | Owner | Files |
|---|---|---|
| Core engine | coordinator | `common/script_values/hp_favor_source_values.txt`, `common/scripted_effects/hp_favor_source_effects.txt`, `common/scripted_triggers/hp_favor_source_triggers.txt`, `common/modifiers/hp_neglect_modifiers.txt`, `events/harem_politics/consort_favor_events.txt`, `common/scripted_effects/calyver_favor_effects.txt`, `common/scripted_effects/calyver_favor_pool_effects.txt`, `common/script_values/calyver_favor_pool_values.txt`, `common/script_values/calyver_consort_dynamic_values.txt`, `common/character_interactions/hp_gift_interactions.txt`, `common/character_interactions/calyver_character_interactions.txt`, `common/scripted_effects/calyver_event_effects.txt`, `common/on_action/hp_favor_source_on_actions.txt`, `common/decisions/hp_test_decisions.txt`, `localization/english/hp_favor_source_l_english.yml` |
| A: children raising | agent A | `common/script_values/calyver_child_care_values.txt`, `common/scripted_effects/calyver_child_care_effects.txt`, `common/modifiers/calyver_child_care_modifiers.txt`, `common/on_action/calyver_child_care_on_actions.txt`, new `common/scripted_effects/hp_child_condition_effects.txt`, new `common/modifiers/hp_child_condition_modifiers.txt`, `localization/english/calyver_child_care_l_english.yml`, new `localization/english/hp_child_conditions_l_english.yml` |
| B: intrigue plots | agent B | new `events/harem_politics/hp_harem_plot_events.txt`, new `common/scripted_effects/hp_harem_plot_effects.txt`, new `common/scripted_triggers/hp_harem_plot_triggers.txt`, new `common/script_values/hp_harem_plot_values.txt`, new `common/secret_types/hp_secret_types.txt`, new `common/on_action/hp_harem_plot_on_actions.txt`, new `localization/english/hp_harem_plots_l_english.yml` |
| C: guardianship, focus, rules | agent C | `common/game_rules/calyver_game_rules.txt`, `localization/english/calyver_game_rules_l_english.yml`, `common/scripted_triggers/zzz_calyver_vanilla_trigger_overrides.txt`, new `common/focuses/00_education_focuses.txt` (vanilla copy), new `common/character_interactions/zz_hp_education_interaction_overrides.txt` (vanilla copies), new `common/scripted_effects/hp_guardianship_effects.txt`, new `common/scripted_triggers/hp_guardianship_triggers.txt`, new `common/on_action/hp_guardianship_on_actions.txt`, new `localization/english/hp_guardianship_l_english.yml` |
| D: GUI | agent D | `gui/harem_window.gui`, `common/scripted_guis/harem_window_scripted_gui.txt`, `common/scripted_effects/calyver_harem_window_effects.txt`, `common/scripted_triggers/calyver_concubine_standing_triggers.txt` (only `calyver_harem_household_relative_trigger`), `localization/english/gui/harem_window_l_english.yml`, new `gfx/interface/progressbars/hp_care_*.dds`, new `localization/english/gui/hp_harem_window_favor_l_english.yml` |

## Shared names

### Game rules (agent C defines; everyone may read)

- `calyver_harem_education`: `calyver_harem_education_harem` (default), `calyver_harem_education_heir`,
  `calyver_harem_education_father_focus`, `calyver_harem_education_vanilla`.
- `calyver_harem_child_titles`: `calyver_harem_child_titles_13` (default), `calyver_harem_child_titles_16`,
  `calyver_harem_child_titles_allowed`.

### Triggers and values (coordinator defines in `hp_favor_source_triggers.txt` / `hp_favor_source_values.txt`)

- `hp_is_harem_child_trigger = { LIEGE = <ruler> }`: root is a living child (`is_adult = no`) of LIEGE, at LIEGE's
  court, whose other parent is an active harem member of LIEGE with `var:favor`.
- `hp_harem_child_mother_effect = { LIEGE = <ruler> }`: root = a child; saves its other parent (mother for a male
  LIEGE, father for a female one) as `scope:hp_child_mother`, if any.
- `hp_mother_type_value` (root = a consort): 1 Nurturing, 2 Balanced, 3 Self-serving, 4 Neglectful, 5 Kingmaker.
- `calyver_harem_spending_level` (root = ruler, existing): 0 None, 1 Low, 2 Medium, 3 High, 4 Lavish (from
  Splendor level 5). Handle 4 in every spending table (spec section 20).
- `hp_harem_education_level` (scope: ruler): the same five levels for the children's education, set by the Head's office
  (spec section 22k, Oversee Education). The education chance and the yearly skill gain read this one.
- Favor tier limits (existing): `forgotten_consort_lower_limit` 0, `unfavored_consort_lower_limit` 97,
  `neutral_consort_lower_limit` 290, `favorite_consort_lower_limit` 675, `beloved_consort_lower_limit` 868.
  Tier modifiers (existing): `forgotten_consort_modifier`, `unfavored_consort_modifier`, `favored_consort_modifier`,
  `beloved_consort_modifier` (Neutral has its own sync effect).

### Variables the core engine writes each update (player harems)

On each **consort**:

| Variable | Meaning |
|---|---|
| `favor` | Shown favor (0–964), drives the tier (existing name) |
| `hp_fav_earned` | Earned favor |
| `hp_fav_b_intimacy`, `hp_fav_b_gifts`, `hp_fav_b_events` | Bonus buckets |
| `hp_fav_points` | Claim points |
| `hp_fav_claim` | Her own claim (favor a month) |
| `hp_fav_claim_kids` | The children's part of her claim (after pressure) |
| `hp_fav_received` | What the pot paid her this update (own + children's part) |
| `hp_fav_floor` | Her even base share |
| `hp_fav_kids_passed` | What she passed to her children this update |
| `hp_fav_relation` | Ruler relation flow |
| `hp_fav_income` | Her monthly income (target ÷ 20) |
| `hp_fav_target` | Target earned favor |

Claim-point group values for tooltips (root = consort, `scope:harem_liege` set): `hp_claim_pts_rank`,
`hp_claim_pts_age`, `hp_claim_pts_looks`, `hp_claim_pts_body`, `hp_claim_pts_match`, `hp_claim_pts_motherhood`,
`hp_claim_pts_novelty`, `hp_claim_pts_backing`, `hp_claim_pts_health`, `hp_claim_pts_other`.

On the **ruler**: `hp_fav_pot` (whole pot this update), `hp_fav_base` (base after war/stress), `hp_fav_surplus`
(what the pot could not place; up to 100 of it feeds Splendor), `hp_fav_short` (set when claims exceeded the pot).

On each **harem child** (player harems), added every update by the engine:

| Variable | Meaning |
|---|---|
| `hp_care_received` | Sum this care-year of what the child received |
| `hp_care_need` | Sum this care-year of the child's need (1.0 a month, less with a Stewardship mother) |
| `hp_care_bar` | 0–100 position on the care bar for the year so far. Bands: Harsh 0–20, Hardship 20–40, Ordinary 40–65, Pampered 65–85, Over-pampered 85–100 |

Agent A resets `hp_care_received` / `hp_care_need` on the birthday after judging the year. Agent A also sets
`hp_care_level` (0 Harsh, 1 Hardship, 2 Ordinary, 3 Pampered, 4 Over-pampered) on the birthday, for all harem
children including AI harems (AI: from the mother's tier, spec section 9), and sets `hp_care_bar` for AI children
to the band middle (10/30/52/75/92).

Plot hooks the engine honours: a child with `var:hp_care_starved` set (agent B sets it with `years = 1`) receives
half its share.

### Effects the core engine provides

- Existing gain/loss effects keep their names and now feed the Events bucket (halved, spec section 8):
  `calyver_favor_{huge,big,medium,moderate,minor,micro}_{gain,loss}_effect`.
- `hp_favor_bucket_add_effect = { BUCKET = intimacy|gifts|events VALUE = <number> }`, root = consort: adds to the
  bucket within its cap and refreshes shown favor and tier modifiers at once.
- `hp_favor_refresh_effect`, root = consort: recomputes shown favor from earned + buckets and resets tier modifiers.

### Modifiers other parts may add directly

- Neglect (coordinator, `hp_neglect_modifiers.txt`): `hp_neglect_threadbare_modifier`,
  `hp_neglect_quarters_modifier`, `hp_neglect_underfed_modifier`, `hp_neglect_unattended_modifier`,
  `hp_neglect_mocked_modifier`, `hp_neglect_malnourished_modifier`, `hp_neglect_ailing_modifier`,
  `hp_neglect_forsaken_modifier`, `hp_neglect_pawned_jewels_modifier`, `hp_neglect_bitter_modifier`.
- Child conditions (agent A, `hp_child_condition_modifiers.txt`): `hp_child_cond_<name>_modifier` for
  `underfed, malnourished, chills, fevers, teased, bullied, eavesdropper, shadow_eyed, toughened, scrapper,
  withdrawn, silent, envious, resentful, chores, drudgery, well_fed, overfed, tutored, tutors_dismissed, attended,
  sheltered, doted_upon, indulged, courtly_manners, haughty, arms_lessons, little_tyrant, books_scrolls,
  daydreamer, playmates, entitled`. Agent A provides `hp_child_condition_add_effect = { CONDITION = <name> }`
  (respects the 3-condition cap and pairs). Plots (agent B) call it. A condition may also be added by plots for a
  child of any tier; A's yearly logic treats every held condition by its rules.
- Plot hook for education: child `var:hp_edu_plot_penalty` (agent B sets, `years = 1`) = −15% on agent A's
  education roll.

## Review-fix round additions (2026-12-15)

The coordinator's engine now also writes, each player update:

| Where | Variable | Meaning |
|---|---|---|
| consort | `hp_fav_pts_rank`, `hp_fav_pts_age`, `hp_fav_pts_looks`, `hp_fav_pts_body`, `hp_fav_pts_match`, `hp_fav_pts_motherhood`, `hp_fav_pts_novelty`, `hp_fav_pts_backing`, `hp_fav_pts_health`, `hp_fav_pts_other` | Stored claim-point groups (they add up to `hp_fav_points`, before its minimum of 1). GUI should read these instead of recomputing. |
| harem child | `hp_fav_hkid` | Set (value = the liege) on every harem child at each update of a player harem; cleared from all the liege's children at the start of the next update and set afresh. Cheap "is a harem child of a player harem" check for GUI and other parts (it may linger on a child who left the harem until the next update). |
| ruler | `hp_harem_head` | The Head of the Harem found this update (a character), removed when none. Use instead of calling `calyver_harem_find_head_effect` again. |

Debug hooks other parts must honour (set only by debug decisions):

| Variable | Owner | Meaning |
|---|---|---|
| child flag `hp_test_no_death` | A | `calyver_child_care_year_effect` skips its death roll while the child has this character flag. |
| ruler var `hp_test_plot_outcome` | B | 1 succeeded unnoticed, 2 succeeded and caught, 3 failed and caught, 4 failed unnoticed: `hp_plot_resolve_effect` uses it instead of its two random rolls. |
| ruler var `hp_test_force_discovery` | B | The yearly discovery check treats its chance as 100. |
