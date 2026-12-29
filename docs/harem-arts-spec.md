# Harem Politics: arts of the harem (spec)

Status: steps 1 to 3 of section 13 are built (2026-12-24), not yet tested in the game; the rest is design. Event texts are in `harem-arts-events.md`.
Numbers are starting values. The exact bonuses are left open until the system is built and can be tried in play.
"She" stands for the scripted pronoun throughout.

---

## 1. Decided

- Ten arts, two to a skill. One art to a consort, shown as a modifier with three steps: Beginner, Accomplished, Renowned.
- Favor from an art is a flat boost to the favor shown. It takes nothing from the pot and doesn't fade.
- The ruler's taste is the two arts of their own education skill. A Brave ruler likes Martial Pursuits as well.
- **Each Renowned consort gives the ruler one simple modifier. Only Renowned does:** Beginner and Accomplished are for herself.
- **Each Renowned consort makes one Work:** a court artifact or a personal one, as the ruler chooses. It is built as an
  inspiration, like vanilla's, with our own events and without touching vanilla's.
- **The harem gets a Reputation** from the arts it is strongest in: another simple modifier on the ruler, with a small downside.
- **Martial Pursuits** (riding, archery or swordplay) take the place of Courtly Activity and its nine activities by culture (section 4).
- A beaten Renowned consort drops to Accomplished and resents it.
- Some newcomers arrive with an art.
- The dark uses of the quiet arts are a game rule.
- No interactions and no decisions of its own: everything comes through events and through what the harem already does. The one
  button is vanilla's own, for paying for an inspiration.
- Nothing here depends on the Harem Fête, which is a stopgap.
- Player harems only. AI harems skip all of it.

| Skill | Shown art | Quiet art |
|---|---|---|
| Diplomacy | Music | Storytelling |
| Martial | Martial Pursuits | Board Games |
| Stewardship | Needlework | Cooking |
| Intrigue | Dance | Gardens and Remedies |
| Learning | Verse | Brushwork |

---

## 2. How it fits together

```
 Harem Graces ──> an art ──> practice ──> Accomplished ──> proving ──> RENOWNED
 (Head's task)               lessons      court posts                   │
                             visits       Splendor                      ├──> a modifier on the ruler (while she is here)
                             posts        favor                         ├──> one Work, made as an inspiration (stays after her)
                                                                        └──> points towards the harem's Reputation
                                                                                     │
          newcomers and beginners lean to the arts the harem is known for <──────────┴──> a modifier on the ruler
```

| Part | What feeds it | What it feeds |
|---|---|---|
| Harem Graces | Cultivate Graces, or arriving with them | Opens an art; needed for Renowned |
| Practice | Lessons, court posts, Visit Harem, events | The next step |
| Steps | Practice and talent | Favor, the art's skill, Splendor, Reputation, court posts, plots |
| Favor from an art | The step, and the ruler's taste | The tier, and through it the votes behind harem authority |
| Renowned | A proving, or a contest won | The ruler's modifier, a Work, a pupil |
| Works | A Renowned consort, gold, about a year | An artifact with a bonus of its own, and Reputation |
| Reputation | Steps and Works | The ruler's modifier and its small downside, who arrives, what beginners choose |

The circle from Reputation back to new arts can't run away: an art has one Renowned consort at a time, and she makes one Work.

---

## 3. From Graces to Renowned

- **Graces first.** Within 3 to 12 months of learning Harem Graces, a consort takes up an art, or sooner if the Head teaches her.
- **Without Cultivate Graces** the harem teaches its own, one consort every 18 to 30 months by the teacher's diplomacy (the task: 3
  to 10). The Head comes first, within a few months of taking the office; then the spouses, and only then the concubines. They learn
  from the family in the harem, who need no Graces themselves; if there is none, from a consort who knows them; if nobody does, from
  the ruler.
- **Choosing an art.** She asks the ruler (`hp_arts.0001`) only if she is a friend or a lover with an opinion of 50 or more. Everyone
  else makes up her own mind. She offers the two arts she leans to; whether one is to the ruler's taste is luck. If the ruler picks an art to the taste of their own education, the ruler loses stress and she starts with
  25 practice.
- **No exceptions.** Nobody has an art, and no event of the arts is about her, before she has learned Graces. Newcomers who arrive with
  an art arrive with Graces too.
- **A natural talent** is rare and goes far: once it is noticed and seen to, she is Accomplished at once (or halfway from there to
  Renowned) and learns three times as fast.

| Step | Needs | Art's skill | Favor | To the ruler's taste |
|---|---|---|---|---|
| Beginner | Graces | +1 | +20 | +45 |
| Accomplished | Practice 100, talent 40 | +2 | +45 | +80 |
| Renowned | Practice 100, talent 60, Graces, and a proving | +3 | +80 | +130 |

An art to the ruler's taste counts for as much as the next step. **Texts never give these numbers.** They use the words of the
mod's favor tooltips: small (20), noticeable (45), significant (80), great (130). Practice is given in percent.

### One modifier

A consort has a single modifier for all of this, and it changes with her. There is never a second one beside it.

**Harem Graces → Beginner → Accomplished → Renowned**

- It keeps what Harem Graces gave and adds the art's skill. Splendor, the prestige from Cultivate Graces and Present a Jariya still
  count her as taught (`hp_has_graces_trigger`).
- Its name says both: "Harem Graces: Riding (Beginner)", or in a fitting post "Harem Graces: Court Musician (Accomplished)". The
  description has two lines, what she does and what it does for her favor, and the game's numbers follow.
- **It goes back as well.** Losing a contest or her place takes Renowned back to Accomplished. A Forgotten consort gets out of
  practice (4 of 100 a month): after about two years Renowned becomes Accomplished, a year later she is a Beginner, and a year after
  that she gives it up and is left with Harem Graces. She takes something up again once she is no longer Forgotten.

| Icon | Arts |
|---|---|
| Vanilla | Storytelling (book), Board Games (pawn), Needlework (cloth), Cooking (food), Verse (quill), Gardens (sprout), Riding (horseshoe), Swordplay (prowess), Harem Graces (speech bubble) |
| New, in vanilla's style | Music, Dance, Brushwork, Archery |

### Talent, 0 to 100, for each art

| Part | Points |
|---|---|
| The art's skill | 2.5 a point, up to 50 |
| A hidden gift (about one consort in ten, for a random art) | 40 |
| Traits | 10 each, between -20 and +20 |
| A fitting tradition of her culture | 10 |

| Art | Helps | Hinders | Tradition |
|---|---|---|---|
| Music | gregarious, lifestyle_reveler | shy | music_theory |
| Storytelling | eccentric, deceitful | stuttering, lisping | storytellers |
| Martial Pursuits | athletic, brave | craven | horse_lords, devoted_horsemanship, land_of_the_bow, longbow_competitions, martial_admiration |
| Board Games | patient, strategist | impatient | fp2_strategy_gamers |
| Needlework | patient, diligent | lazy | artisans |
| Cooking | gluttonous, generous | inappetetic | culinary_art |
| Dance | lustful, athletic | clubfooted, shy | festivities |
| Brushwork | shy, patient | blind, impatient | scholar_officials, artisans |
| Verse | lifestyle_poet, journaller | impatient | poetry |
| Gardens and Remedies | lifestyle_gardener, lifestyle_herbalist | lazy | gardening, medicinal_plants, ce1_ritual_washing |

Education and intellect are not counted again: they are already in the skill.

### Practice, 0 to 100

- **Each month:** talent ÷ 20. Diligent or Ambitious x1.25, Lazy x0.5. Underfed or Malnourished x0.5. None while imprisoned
  or incapable.
- **A lesson:** +25.
- **In a fitting court post** (section 9): double.
- **Leaving the harem:** she keeps her art, but Renowned drops to Accomplished.

---

## 4. Martial Pursuits

One art with three forms: riding, archery or swordplay. A consort has one of them, for good. It appeals to a ruler who fights: one with
a martial education, or a Brave one.

"Martial Pursuits" is the name of the art in lists and rules. On the consort herself the player reads what she really does: "Harem
Graces: Archery (Renowned)".

| Form | Weight | Posts |
|---|---|---|
| Riding | 50 | Master of Horse |
| Archery | 40 | Master of Hunt; Master of Entertainments where women don't hunt |
| Swordplay | 10, and only with one of the reasons below | Personal Champion; Bodyguard (concubines only) |

Swordplay needs one of these: prowess 12 or more (weight +20), Brave (+10), Shieldmaiden or Blademaster (+60), or that she may go to war at
this court (+20). Vanilla opens the posts of Champion and Bodyguard only to those who may, so elsewhere swordplay is good for favor alone.

Culture and religion have no say otherwise. Until 2026-12-24 there were nine activities by heritage, with rules for each religion; that was too
much for one art, and swings or boats didn't impress a ruler who fights. What that costs is falconry, the best attested of them for the
noblewomen of Europe.

### How it fits

- **Riding** fits nearly everywhere: women on horseback playing polo are among the figures of Tang tombs, noblewomen in Europe rode to
  hunt, and on the steppe everyone rides.
- **Archery** fits India, Japan and the steppe best. Megasthenes tells of armed women who guarded the king of Magadha, and the Kama Sutra
  counts practice with sword, staff, bow and arrow among a woman's sixty-four arts.
- **Swordplay** is rare on purpose. Tomoe Gozen, a warrior of the 12th century, is sometimes called her lord's concubine (it is debated
  whether she lived), and in 1296 women with lances and shields walked in the king's procession at Angkor.

### In script

- She keeps `hp_art = flag:activity` and `hp_art_activity = flag:riding`, `archery` or `swordplay` (`hp_art_choose_activity_effect`). The flag
  still has its old name, so that saves from before go on working.
- A consort with one of the old activities gets one of the three at the next monthly tick (`hp_art_activity_known_trigger`).
- Modifier names can't change with a variable, so there are three modifiers for each form, with the same effects. A script writes them.

---

## 4b. Brushwork

One art, and what it is goes by the court (`hp_court_writes_trigger`): **calligraphy** in China, Korea and Japan and in the settled Muslim
realms, **painting** everywhere else, tribes and nomads included. Skill, modifiers, plots and post are the same; only the texts differ
(VARIANT in the script that writes them). The Court Artist's name goes by a narrower rule (`hp_court_calligrapher_trigger`): China, Korea and
Japan only.

It took the place of Perfumes on 2026-12-25, which was too close to Gardens and Remedies and became a part of it. A consort who made perfumes
has Gardens and Remedies from the next monthly tick on, with the same step and practice.

- **China:** Shangguan Wan'er was a consort of Emperor Zhongzong and drafted his edicts (before the game's time). Empress Yang of the Song
  could write in her husband's hand, and used it to get her way.
- **Japan:** at the Heian court, handwriting was a sign of breeding, and letters were a large part of courtship.
- **Muslim courts:** Arib, a favorite of Caliph al-Amin who died around 890, was trained in calligraphy as well as in music and chess.
- **India:** in Harsha's play Ratnavali (7th century) a maid of the queen's paints the king's portrait, and he falls in love with her when he
  finds it. The Kama Sutra counts writing and drawing as one art.
- **The steppe:** Khitan nobles painted (Prince Yelu Bei, 10th century). There is no record of a consort who did.

---

## 5. What a Renowned consort brings the ruler

One modifier for each, on the ruler, **and only from Renowned**. Beginner and Accomplished raise her own favor and skill, and give
the ruler nothing directly. One stat, always good, no conditions to read. The stats are first ideas.

| Art | Modifier | Stat |
|---|---|---|
| Music | Music in the Evening | More stress lost |
| Storytelling | A Good Storyteller | Courtiers' and guests' opinion |
| Martial Pursuits | Training Together | Prowess |
| Board Games | A Game Every Night | Martial |
| Needlework | Dressed for Court | Prestige each month |
| Cooking | Well Fed | Health |
| Dance | Dancing After Supper | Fertility |
| Brushwork | A Fine Hand | Other rulers' opinion |
| Verse | Poems in Your Praise | Vassals' opinion |
| Gardens and Remedies | The Harem's Garden | Resistance to epidemics |

- It lasts as long as she is Renowned, at court, free, and not Forgotten. If she is neglected that far, it stops until she is
  better treated. That gives the ruler a reason to look after her.
- When she dies, leaves or is beaten, it ends. If she was beaten, the winner brings the same one.

---

## 6. Works

A Renowned consort has one great piece of work in her. **It is an inspiration, like vanilla's**, so the player already knows how it
works: her portrait gets the icon, vanilla's alert says that someone at court is inspired, the button on her pays for it, and the
progress wheel stands at the bottom of the screen.

### How it runs

| Stage | What happens |
|---|---|
| 1. She is inspired | One to two years after she becomes Renowned. Vanilla's alert and icon |
| 2. The ruler pays | Vanilla's own button, or not at all. The idea waits; nothing is lost |
| 3. **What will it be?** (`hp_arts.0401`) | She describes two pieces, one for the court and one for the ruler, and the ruler picks |
| 4. **While she works** (`hp_arts.0411` to `.0416`) | About a year. Two or three events that make it faster, slower, better or worse |
| 5. **Finished** (`hp_arts.0402`) | The artifact. Masterwork, or famed if her talent is 80 or more. She is its maker in the artifact's history |

If she dies, is imprisoned or leaves first: `hp_arts.0403`. Her pupil can finish it, and keeps the progress made so far.

### How it stays out of vanilla's way

- **Types of our own:** `common/inspirations/hp_inspirations.txt` adds one for each art (`hp_music_inspiration` and so on), each with
  its own icon in `gfx/interface/icons/inspirations`. The folder takes additions, so no vanilla file is copied or changed.
- **Events of our own:** vanilla's inspirations call vanilla's on_actions from their own definitions. Ours call `hp_inspiration_start`,
  `_ongoing` and `_completed`. Neither set can fire for the other.
- **One at a time:** a character can only have one inspiration. If a consort is busy with one of vanilla's, ours waits for it. While
  she has ours, vanilla gives her none.
- **Length:** ten steps, the game's fixed number, at a 75% chance a month: 13 months on average. Events move it with
  `change_inspiration_progress`. While Run the Palace Workshops is going the chance is 100%: ten months.
- **Cost:** vanilla's own scale by her skill; a quarter less while the Keeper sees to Household Spending.
- **To check in the game:** whether all of it shows without the Royal Court DLC. If it doesn't, `hp_arts.0401` asks for the money
  itself, and the rest runs on a timer.

### What she makes

| Art | For the court | For the ruler |
|---|---|---|
| Music | A harp (`pedestal_david_harp`) | A small book of songs (`pocket_book`) |
| Storytelling | A book of her stories (`book`) | One story, written down (`scroll`) |
| Martial Pursuits | A cup for a yearly race or match (`goblet`) | Riding: spurs (`pas_darmes_spurs`). Archery: a bow (`bow`). Swordplay: a dagger (`dagger`) |
| Board Games | A board with carved pieces (`go_board_game_artifact`, `fp2_2p_chess_board`) | A folding travel board (`pocket_fancy_case`) |
| Needlework | A hanging (`tapestry`) | A clasp for a cloak (`brooch`) |
| Cooking | A serving dish (`plate`) | A case of spices (`pocket_fancy_case`) |
| Dance | A bronze figure of her (`statuette`) | One of her bracelets (`oxus_bracelet`) |
| Brushwork | A large painting, or a page of writing (`tapestry`) | A small book, painted or written by hand (`pocket_book`) |
| Verse | A book of poems (`book`) | A ring with a line engraved in it (`ring`) |
| Gardens and Remedies | A book of plants (`indian_book`) | Pressed flowers (`flowers`) |

- **Personal piece:** the same kind of bonus as her modifier, but smaller. So part of what she brought stays when she is gone.
- **Court piece:** court grandeur, and a little of her art's bonus. Without a royal court, only the personal piece is offered.
- **It counts for the Reputation for as long as the ruler owns it.** An heir who inherits the artifacts inherits that part of
  the Reputation. Giving a Work away, or losing it, takes its points along.
- **Harem Masterpiece** (the decision at Splendor 7) stays as it is, once per ruler. If the harem has a Renowned consort, she
  makes it instead of the Head, and it counts as a Work of her art.

---

## 7. The harem's Reputation

What the harem is known for outside its walls. Splendor says how grand the harem is; Reputation says what for.

| Reputation | Arts | Brings (first ideas) | Small downside |
|---|---|---|---|
| Songs and Stories | Music, Storytelling | Popular opinion; tyranny fades faster | Less dread: people laugh at the songs about you |
| Arms and Strategy | Martial Pursuits, Board Games | Opinion of glory hound vassals; prowess | Clergy's opinion: they think that your consorts shouldn't carry weapons |
| Fine Living | Needlework, Cooking | Powerful vassals' opinion | The harem costs more to keep |
| Allure | Dance, Gardens and Remedies (perfumes) | Attraction; personal schemes | Less piety each month: people talk |
| Learning | Verse, Brushwork | Clergy's and courtly vassals' opinion | Opinion of glory hound vassals: they think you have gone soft |

- **Points:** Beginner 1, Accomplished 2, Renowned 4, each Work 2.
- **To gain one:** 8 points in its two arts, 2 more than any other, and Splendor 3. So it takes more than one consort: one who is
  Renowned, with her Work and an Accomplished colleague, is just enough.
- **To lose it:** under 6 points, or another is 2 ahead. Checked once a year.
- **One at a time.** The downside is always smaller than what it brings, about a third. It comes up once as an event
  (`hp_arts.0502`), where the ruler can answer for it.
- **It can be refused.** When it is offered, the ruler can put a stop to the talk, and it isn't offered again for ten years. Nobody
  has to take a downside they don't want.
- **What it does besides the modifier:** someone new found by Select Palace Beauties is twice as likely to have one of its arts,
  and a consort who chooses an art for herself counts them as 10 talent higher.
- **How the news gets out:** the harem is closed, so nobody comes to look. People hear of it through servants' families,
  letters home, dinner guests and envoys (`hp_arts.0501`).

---

## 8. The officers' tasks and the arts

Each of the nine tasks does one thing for the arts, on top of what it does now.

| Task | What it does for the arts |
|---|---|
| Cultivate Graces (Head) | **Built.** Every lesson goes to one consort, and takes her on from where she is: Harem Graces, then an art to take up, then practice in it. Nobody waits for the others. Those without Graces come up twice as often. A lesson in the art is +25 practice, and +1 in its skill up to the same limit; +50 if the Head is Accomplished in it |
| Select Palace Beauties (Keeper) | Newcomers may have an art (section 11) |
| Run the Palace Workshops (Head) | A Work takes about ten months instead of thirteen |
| Keep the Peace (Head) | **Built.** The loser of a contest does not become a rival |
| Oversee Children (Warden) | **Built.** From the age of six, a child whose mother is Accomplished may gain a point in her art's skill on their birthday: 6 to 20% by the strength of the task, and twice that if she is Renowned |
| Order the Chambers (Keeper) | **Built.** The quiet arts are proved to the ruler alone, so those provings come sooner: practice from Accomplished to Renowned counts double |
| Whisper Network (Keeper) | **Built.** Hidden gifts and consorts who teach themselves are noticed twice as often |
| Guard the Household (Keeper) | **Built.** The quiet arts lose their edge in plots (section 10) |
| Household Spending (Keeper) | A Work costs a quarter less |

The strength of the task (60 to 140% by authority, more with Splendor) already sets how often lessons come. The rest is
simply on while the task runs.

---

## 9. Court positions

**Built.** From Accomplished, a consort is suited to certain posts. While she holds one, her practice counts double and she has +3 to
the post's own skill, which raises her aptitude without touching vanilla's files. There is no modifier of its own for that: the
one she has changes, like everything else about her art ("Harem Graces: Music (Accomplished)" becomes "Harem Graces: Court Musician (Accomplished)"), and
changes back when she loses the post. The game has no way to tell her at once, so the monthly tick sees to it.

Doubles add up instead of multiplying: a suitable post +1, Order the Chambers or a Master of Entertainments up to +1.

| Art | Court positions | Open to wives? |
|---|---|---|
| Music | Court Musician | Yes, for players (see below) |
| Storytelling | Court Chronicler (Legends of the Dead), Warden of the Children (ours) | Yes |
| Martial Pursuits | Riding: Master of Horse. Archery: Master of Hunt, or Master of Entertainments where women don't hunt. Swordplay: Personal Champion, Bodyguard | Yes, but not the Bodyguard. Swordplay's only where women may fight |
| Board Games | Court Tutor | Concubines only |
| Needlework | Antiquarian | Concubines only |
| Cooking | Master Cook (ours) | Yes |
| Dance | Master of Entertainments (ours) | Yes |
| Brushwork | Court Artist (ours); Court Calligrapher in China, Korea and Japan | Yes |
| Verse | Court Poet | Yes, for players (see below) |
| Gardens and Remedies | Court Gardener (vanilla's, changed), otherwise Court Physician | Yes |

- Vanilla bars the employer's spouse from the posts of Music and Verse as well. For players that is lifted
  (`court_musician_validity_trigger` and `court_poet_validity_trigger` in `zzz_calyver_vanilla_trigger_overrides.txt`); AI courts keep
  vanilla's rule. Tutor and Antiquarian are still for concubines only: open question.
- **Master Cook:** players only, from a county up, listed just before the Food Taster. By aptitude: food at court costs 5% to 35%
  less, the ruler gains 3% to 15% less stress, and children at court have a tiny to small health bonus. Two tasks: **Control Diet**
  (costs prestige; everyone at court loses weight, and it stops a little below the middle; courtiers' opinion -10; stress loss -15%
  for everyone) and **Host Lively Feasts** (gives prestige by the food amenity and rank; costs gold by the food amenity, 0.04 a month
  and double for each level; everyone gains weight; a moderate to tiny health penalty for the ruler).
  Without a royal court (below a king, or without the DLC) there is no food amenity: the saving is for feasts instead, and the food
  counts as modest for the task.
- **Court Artist:** players only, from a county up, listed just before the Court Poet, and open to tribes and nomads as well. China, Korea
  and Japan have a Court Calligrapher instead: the same post under another name. Learning, with the Master Cook's scale. By aptitude: enemy
  schemes against the ruler are 2 to 10 points less likely to work. Two tasks: **Send Gifts Abroad** (costs gold; other rulers' opinion +3
  to +15, and 5% to 15% more merit where there is merit) and **Keep an Eye on the Harem** (no cost, but the other consorts' opinion of the
  ruler -5). With the second, the Court Artist is one of those who may catch a plotter, at once or in the yearly look into old plots, by
  their intrigue. If they plot themselves, they are harder to catch: 10 points less at once, and half the chance each year.
- **Court Gardener:** vanilla's position, overridden (`zzz_hp_vanilla_court_positions.txt`). Players of any culture but nomads can have one;
  AI rulers still need a tradition with `can_appoint_court_gardener` (Garden Architects or Ephemeral Grace). Aptitude is harder: twice
  Stewardship plus twice Intrigue, up to 50 each, so about 10 / 15 / 20 in both for Average / Good / Excellent. A gardener of a culture with one of the
  traditions has 25 more. Always: courtiers' and guests' opinion +2 to +15 (vanilla: 10), a tiny to small boost to the health of the children at court, and Intrigue +2 for the
  gardener. Three tasks: **Tend the Capital's Gardens** (needs the tradition; vanilla's prosperity for having a gardener and for Public Works
  together, 0.06 to 0.65 against 0.01 to 0.15 for Public Works, at half its cost), **Grow Medicinal Herbs** (a herb at
  random, one the ruler doesn't have, for the ruler and the court: chamomile, a small health boost; mint, general opinion +5; rosemary, Learning
  +1; yarrow, Prowess +2; fennel, fertility +5%; tulsi, spiritual fulfillment gain +25%, for Indian cultures with By God Alone; garlic, plague
  resistance +5, for the ruler with Legends of the Dead; ginger, Learning +5 for the Court Physician alone, which is what treatments go by) and
  **Mix Perfumes** (costs prestige; the gardener has attraction +40, fertility +30%, personal schemes +10 and Intrigue +2 while at it, and gives a
  perfume with the same to one adult at court, mostly the ruler, a consort or a friend, never a rival. It is worth 45 favor to a consort, the
  gardener included). Both work much as the Court Poet's poems do, with a message: a chance each year by aptitude, 20 / 40 / 60 / 80 / 100%, and
  two years for each.
- **Master of Entertainments:** teaches the shown arts, a lesson (+25 practice) every 4 to 12 months by aptitude, and arranges the
  dinner for a public proving, so those come sooner with a good one: +25% practice from Accomplished for each step of aptitude.
- **Warden of the Children:** a storyteller in this post teaches as if her aptitude were one step higher.
- `hp_arts.0601`: an Accomplished consort asks for the post herself, if it is free or its holder has a poor or terrible aptitude and
  a worse one than hers. She asks once in five years, and nobody asks for a post that was refused for five years.

---

## 10. The rest of the harem

- **Favor and tiers.** The boost is added in `hp_fav_shown_value`, so it raises the tier.
- **Harem authority.** Nothing to add. The backing votes go by tier, so a consort raised by her art brings more votes, and the
  quarrel about the Rising Star (`calyver_harem_authority.1003`) can be about her.
- **Splendor.** Accomplished +2 and Renowned +4 in `calyver_harem_splendor_consort_quality`, beside the +3 for Graces. Works count
  for the Reputation and not for Splendor, so nothing is counted twice.
- **Present a Jariya.** **Built.** Opinion +5 / +10 for someone Beginner / Accomplished, beside the +10 for Graces.
- **Summon to Chambers.** From Accomplished, a good night has one more sentence, by art.
- **Neglect.** Underfed or Malnourished halves practice, and a cook may help someone who is (`hp_arts.0301`).
- **Plots.** **Built.** A beaten holder who becomes a rival is already someone the plot system looks at. With the game rule **Arts in Harem
  Plots** on (the default), a consort Accomplished in one of the arts below also picks the plots below twice as often, and they work 15
  points more often. Guard the Household cancels that.

| Art | Plots |
|---|---|
| Storytelling | Whispers, Poison Tongue |
| Board Games | Laying the blame on someone else |
| Cooking | Tainted Dish, Starve the Nursery |
| Brushwork | Lure Away |
| Needlework | Ruined Gown |
| Gardens and Remedies | Barren Herbs, Bitter Herbs |

  When she is caught, `hp_harem_plot.0101` has one more sentence that points to her art.

---

## 11. The events the mod already has

What each one gains. Their texts stay as they are, except where a line is named; the new lines are in section 10 of the events file.

**Consorts with an art take the part it fits**

| Event | Now | With arts |
|---|---|---|
| `harem_politics.0016` An Enchanting Stroll | Three new consorts dance; the text goes by diplomacy | Consorts with Dance are picked first. Good text if one is Accomplished, decent if one is Beginner. All three gain 10 practice in Dance |
| `harem_politics.0018`, `consort_events.0006` Singing in mourning | Any consort | A musician is picked first. In `consort_events.0006` she has hired a singing teacher, so she takes up Music if she has no art |
| `harem_politics.0024` Requesting a Performance | Candidates by diplomacy and traits | Consorts with Music, Dance, Verse or Storytelling are picked first, and the tooltip names the art and step |
| `harem_politics.0025` / `.0026` The Performance | Instrument, song, poem or dance at random; it may go badly | She performs her own art (one new text for Storytelling). Bad only one time in ten if Accomplished, never if Renowned |
| `harem_politics.0028` A Calming Touch | Any consort | Twice as likely to be one who is Accomplished |
| `harem_politics.0040` Forgotten Faces | Two consorts perform at a family banquet | Two with Music or Dance are picked first; 10 practice each |
| `harem_politics.0051` A Warm Gesture | Any consort brings a drink | A cook is picked first, and her drink works for three years instead of two |
| `harem_politics.0053` A Graceful Performance | A consort dances at a feast | A dancer is picked first. See "Provings" below |
| `harem_events.0004` A Pleasant Meeting | A random pastime | Her own art, with new lines for the arts it lacks |
| `harem_events.0011` The singer who is scolded | Any consort | A musician is picked first. Letting her finish the song gives 10 practice |
| `harem_events.2000` Silkworm Goddess Ceremony | The leader's learning decides | A leader who is Accomplished in Needlework counts as having 4 more learning. A successful ceremony gives every needlewoman 10 practice |
| `consort_events.0028` A consort becomes a Poet | Gains the trait | Takes up Verse if she has no art |

**Provings.** If a dancer who is ready to be Renowned dances in `harem_politics.0053`, the answer "Brilliant! Truly astonishing."
makes her Renowned, and `hp_arts.0201` doesn't come. The same goes for praise in `harem_politics.0025` for Music, Dance, Verse and
Storytelling.

**Arriving with an art**

| Event | Who arrives |
|---|---|
| `harem_politics.0017` | The attendant who was a seamstress: Accomplished in Needlework |
| `harem_politics.0032` | The musician: Accomplished in Music |
| `harem_politics.0038` | The dancer who is taken in: Accomplished in Dance |
| `harem_politics.0043` | The servant singing in the bathhouse: Accomplished in Music |
| `hp_splendor.0001` | An art among the finds, weight 22 beside "skilled": Beginner three times in four, otherwise Accomplished. A Poet arrives Beginner in Verse. One new line for each art |

**Herbs and poison**

| Event | With arts |
|---|---|
| `harem_politics.0012` Making an unwanted consort barren | A gardener notices the herbs twice as often as others do |
| `consort_events.0019` / `.0020` A threatening consort | Accomplished in Gardens counts as a Herbalist. The same everywhere the mod asks for that trait |
| `harem_politics.0051` -> `.0052` The poisoned drink | With a Renowned consort in Gardens at court, other than the poisoner, `hp_arts.0701` comes instead: she saves the ruler's life |

**Visit Harem** gets the ten scenes `hp_arts.0101` to `.0110` beside the events it rolls now.

---

## 12. How often

- At most one arts event in three months, leaving out what follows from a choice already made.
- Consorts who are neither close to the ruler nor Favored take up their arts without an event: a message only.
- A contest for the same art: once in five years.
- A Work: one for each Renowned consort. A Reputation: checked once a year.
- **The stories** (`hp_arts.1101` to `.2005`): one consort, one matter, no rival offers. Each needs an Accomplished or Renowned consort
  and something that is going on already: a war, a scheme, a quarrel with a vassal, a death, an illness, a birth. Each comes once
  in ten years at most, and they share the limit of one arts event in three months.

| Trigger | Events |
|---|---|
| Household tick (monthly, players only) | Taking up an art, provings, contests, scenes among consorts, court posts, the stories |
| Our inspiration types | `hp_arts.0401` to `.0416` |
| Yearly | Reputation: `hp_arts.0501`, `.0502` |
| Visit Harem | The ten scenes |
| Death of a Renowned consort | `hp_arts.0304` |
| `harem_politics.0051` | `hp_arts.0701` |

---

## 13. Build order

1. **Built.** Talent, practice, the modifiers (27 for nine arts, 9 for the Martial Pursuits), favor, Splendor, arrivals; `hp_arts.0001` to `.0004`
2. **Built.** Provings, contests, the ten ruler modifiers; `.0201` to `.0212`
3. **Built.** The officers' tasks, court positions, plots and the game rule; `.0601`. Works faster (Palace Workshops) and cheaper
   (Household Spending) wait for step 4, and the lines for Summon to Chambers for step 6
4. Works on the inspiration system; `.0401` to `.0416`
5. Reputation; `.0501`, `.0502`
6. Visits, scenes among consorts, and the additions to existing events; `.01xx`, `.03xx`, `.0701`
7. The stories, one art at a time; `.11xx` to `.20xx`

Kept on the consort: `hp_art` (flag), `hp_art_activity` (flag), `hp_art_progress`, `hp_art_gift`, `hp_art_work_made`. On the ruler:
`hp_art_star_<art>` for whoever is Renowned in it, `hp_harem_reputation`. On an artifact: `hp_art_work` (flag of its art).

### Where it is

- By hand: `hp_arts_effects.txt`, `hp_arts_events.txt`, `hp_arts_l_english.yml`, `hp_arts_on_actions.txt`
- What has to be said once for each art, from one table: `hp_arts_modifiers.txt`, `hp_arts_values.txt`, `hp_arts_triggers.txt`,
  `hp_arts_generated_effects.txt`, `hp_arts_customizable_localization.txt`, `hp_arts_generated_l_english.yml`
- Hooks: the monthly tick (`calyver_household_monthly_effect`), favor (`hp_fav_buckets_value`), Cultivate Graces
  (`hp_head_duty_graces_work_effect`), Splendor (`calyver_harem_splendor_consort_quality`), Select Palace Beauties
  (`hp_beauty_wits_effect`, `hp_splendor.0001`), arrivals (`harem_politics.0017`, `.0032`, `.0038`, `.0043`), a new player
  character (`hp_favor_player_change_effect`)
- Testing, in debug mode: the decisions Arts Report, Advance the Arts, Ask for a Post and Ready to Be Renowned

### Bugs found on the way, fixed 2026-12-24

- `harem_politics_events.txt`: three checks for a Food Taster in the poisoned drink asked for the aptitude of the Harem Keeper's
  post, so a good Food Taster might give no protection there.
- `harem_politics.0012`: a fragrance that is recognized showed the text for herbs.
- `calyver_yearly_on_actions.txt`: the check for an unsettled harem asked for an AI ruler, so a player's consorts always got the
  extra 15% chance that nothing happens.
