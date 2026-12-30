# Visit the Harem (rough first version, 2026-12-25)

Built to be tried in the game before it is designed properly. The numbers are placeholders. Player harems only.

## The idea

The Visit button is always active (you must be well and available, with two grown consorts at court). There is no cooldown on the
harem. Each **door** has a state of its own, and events wait behind the doors instead of popping up.

## Where things are

| Part | File |
|---|---|
| The events (0001 courtyard, 0010/0011/0013/0014 rooms, 0020 hall, 0030/0031 children, 0040 garden, 0050 officers, 0060/0061 keys) | `events/harem_politics/hp_visit_events.txt` |
| Effects, promises, the monthly tick, debug | `common/scripted_effects/hp_visit_effects.txt` |
| Which event waits behind which door (written by `ck3tools/hp_visit/gen_doors.py`) | `hp_visit_door_effects.txt`, `hp_visit_event_triggers.txt`, `hp_visit_news_*` |
| The gallery of portraits | `gui/event_window_widgets/event_window_widget_hp_visit_gallery.gui` |
| Interactions: Go to Their Room; Visit the Harem: Test (debug, on yourself) | `common/character_interactions/hp_visit_interactions.txt` |

The window is vanilla's own `visit_settlement_window`; the gallery is put into it by the event. A click on a portrait notes who it was
and takes the option that has `reason = hp_visit_pick`.

## Doors

- Open; expects you (a question about their art waits there); closed (6 months after a visit, 3 if they live Next to Yours); ill;
  doesn't open (a broken promise for 5 years, a rival, opinion of -50 or less); locked by you; away.
- Closed: knock again, once in 3 months (friends, lovers and the Beloved are likelier to open). Ill: go in, or pay a physician.
  Doesn't open: apologize (diplomacy), pay, send a friend, or have it opened.
- Sitting down together: favor by how long it has been (small, modest from 6 months, noticeable from 12, significant from 36 or the
  first time), one step less if three others were seen this year.

## Events behind the doors

- Game rule *Events in the Harem*: Behind the Doors (default) or As They Come.
- Each month there is a chance (30%, less the more is waiting) that one of the current events lights a door. It waits 6 months, and
  the same event doesn't come back for 3 years. At most three wait at once, one to a room.
- Own rooms, common hall, children's rooms, garden, officers' room; the quarrels of the Head and the Keeper wait in the officers' room.
  `hp_arts.0001`-`0004` wait at the consort's own door, and come to you if you didn't.
- Three still come on their own: a miscarriage (0022) and two letters (0029, 0048).
- The event's conditions are copied, so a door is only lit if it can happen. Run the script again when those events change.

## Promises

Asked for after a talk: a post, a match for a grown child, land for a child who may rule, a relative at court, a relative out of your dungeon, peace
with a rival, a better room, to come again. "You have my word" (3 at most, 3 years, 1 to come again): great favor if kept, and if not a
loss of favor and a shut door. "I will see": noticeable favor if done, nothing if not. Or no.

## The keys

Next to Yours (always), By the Children (Splendor 2), the Garden Room (3), the Practice Room (4). Somebody can be locked in (can't plot,
isn't seen in the hall or garden) or kept from the children (can't plot against those of others).

## Left out for now

Existing events don't lead back to the courtyard (press Visit again). No news of what you missed. Rooms don't change with time.
