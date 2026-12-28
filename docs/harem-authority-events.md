# Events about Harem Authority: how the texts are written, and what is built (2026-12-28)

Attitude (Cooperative, Civil, Hostile) was dropped as redundant. Quarrels are only less likely while the Head and the Keeper like each other.
Every text of the first round has two or three other versions in `harem-authority-events-review.md`.

## How they are written

- **In the first person, like the game's own events** ("my servants", "she tells me"). About 94 in 100 of vanilla's event texts are. Tooltips say "you".
- Plain and natural: what happened, what each side says, what they want from the ruler. No metaphors, set phrases, lists of three or hints.
- No short closing sentence that lands a point. End on a request, a question or an ordinary fact.
- **What gave the first drafts away** in a blind test against vanilla (2026-12-28, all twelve were spotted): no contractions, nobody saying "my liege", every
  text built as complaint, bridging sentence ("X does not deny it"), reply; the same four answers each time; answers that read as rulings, without a temper.
  So: "can't" and "she's"; servants say "my liege"; name the actual cups, blanket or order; people get angry, rude or silly; a ruler may be cruel, amused,
  bored or loving in the answers; leave out the compromise or "settle it yourselves" from some events.
- **And the second drafts** (all fourteen spotted again, less surely): they read like a household comedy. So: no punchline or comeback to end on, a bored answer
  in few of them, a line of what the ruler feels or notices, servants more formal than consorts, no "a hundred times". The third drafts haven't been tested.
- Not every event in the same shape. Vary who speaks first, and use "Settle it between yourselves" once.
- The answers reply to what was asked, in nine words or fewer.
- Nothing that may be false in play: the Head may be a relative, ill at home, or new; there may be no children; the harem may be tiny or in a hot country.
- Whoever wins is remembered by the third person as having stood up for them, so the text never shows one side harming them.

## Built

The texts are in `localization/english/calyver_harem_authority_l_english.yml`, `calyver_harem_authority.` and the number.

Quarrels, one at a time from `.0001` (a year apart at least):

| | | When |
|---|---|---|
| 1001 | The Head's Allowance | any time; likelier while the Keeper leads or spending is low |
| 1002 | Two Visitors | any time; likelier while the Head leads |
| 1003 | The Head's Place | another wife within reach of the Head's place |
| 1004 | The New Keeper | the Keeper's first year |
| 1005 | In the Head's Name | the Head ill, wounded or away |
| 1006 | Broken Seals | any time (the Head accuses the Keeper) |
| 1007 | The Missing Silver | any time (the Keeper accuses the Head) |
| 1008 | Whom They Ask | the Keeper 15 ahead; the Head complains |
| 1009 | The Gate | the Head 15 ahead; the Keeper complains |
| 1010 | The Keeper or Me | the Head is the ruler's friend or lover, and the Head and the Keeper are rivals or both at -25 opinion or less; once in ten years at most. Keeping the Keeper is 70% to cost the friendship or love, keeping both 35% |

By themselves (`calyver_harem_scenes_check_effect`, monthly, at home; whom it is about is only looked for once the chance has come up, so no lag):

| | | When |
|---|---|---|
| 1011 | The Leaking Roof | the Head has 75 authority or more: 5% a month, two years apart. The ruler can end the favoritism for a year |
| 1012 | Holes in the Robe | the same of a Keeper |
| 1013 | Supper for Two | a eunuch Keeper and a consort who likes them: 1% a month, 3% for a Paranoid ruler, ten years apart |
| 1014 | An Unlocked Door | the Head and a consort who are lovers or could be: 1 in 150 a month, ten years apart. The ruler learns of the secret here, so the game's own confrontation is held back |

In debug mode, Change Harem Authority on yourself starts a quarrel, a complaint, 1013 or 1014.

# Not built: ideas left from the time of attitude

## New answers for events already in the game

- The Head's Place (1003): "You keep your place. [the other consort] keeps the room." Compromise
- In the Head's Name (1005): "Ask the Head before anything important." Compromise

## Cooperative

### A Joint Request

> Dilek and the Keeper have gone through the rooms together, and they want you to see for yourself. The carpets are worn through and the curtains are faded.
>
> They have already picked out new ones. All they need from you is the money.

- "Buy all of it." Gold; Splendor rises, both are pleased
- "Buy the carpets. The curtains can wait." Less gold, a smaller gain
- "Not this year." Both are disappointed

### Covering for Each Other

> "We gave it away," Dilek says, when you ask about a chest of silk that is missing from the stores. "As gifts," the Keeper adds. You ask who received them. Neither of them can remember.
>
> Later a servant tells you that the chest was still there last week. One of them must have lost it, and the other is helping to hide it.

- "I will leave it at that." They grow closer
- "Which one of you lost it?" One of them (the tooltip can't say who) loses authority, and their friendship cracks

## Civil

### A Favor Owed

> "You should not be thanking me," Dilek says, when you tell her how good the feast was. "I forgot about it until the day before. The Keeper was up all night getting it ready."
>
> "It was only one night," the Keeper says. "She would have done the same for me."

- "Then I thank you both." They warm to each other
- "Then I should be thanking the Keeper." The Keeper gains authority, the Head is hurt
- "I still want to thank you, Dilek." The Head gains authority, the Keeper is hurt

## Hostile

### A Truce

> Pulchera wants to help Dilek and the Keeper make peace. She has asked them both to meet her and talk about it, and neither has said yes.
>
> She thinks they would come if they knew that you wanted it. She asks if she may tell them so.

- "Tell them I expect them to listen." Prestige; good odds of peace
- "Try, but leave me out of it." Free; lower odds
- "Let them fight." The hostility goes on
