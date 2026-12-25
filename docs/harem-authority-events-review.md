# Harem authority events: review and rewrites

How to read this:

- **A** is the plainest version, **B** is told through what people say to you, **C** is a little livelier.
- The existing events are written as lines you can paste into the .yml. They use only the bracket commands already in that file for the same person. That file has no lowercase "she/he" for these people, so those sentences repeat the name or use direct speech.
- Quotation marks inside a text are written the way vanilla writes them, as plain `"` inside the outer quotes.
- No contractions, because the mod does not use them elsewhere.
- Three texts say something the game contradicts: 1001, 1004 and 1005. These matter more than the style. They are marked **False in play**.

---

# Part 1: existing events

## 1001 The Purse Strings

**What is off**

- "The Purse Strings": a set phrase. "The Head's Allowance" says what it is about.
- "was the last to hear of it": a storyteller's turn. Say that nobody told the Head.
- "the household has been spending too much": **False in play.** You set the spending yourself, and this event gets twice the weight when it is None or Low (`calyver_harem_spending_level <= 1`).
- "has brought you the accounts": sounds like an office.
- "The cuts fell hardest on [third]": the first sentence says it was the Head's allowance that was cut. **Also wrong if the Keeper wins:** the third person then remembers that the Keeper "Stood up for me in the harem", after the Keeper took their money. The extra line has to leave room for either side to be the helpful one.
- "I will pay the difference myself.": costs prestige and no gold, so the player sees a payment that never happens. "Give back half of it" fits the cost. If you prefer to keep the old meaning, the effect should take gold.

**A, plainest**
```
calyver_harem_authority.1001.t: "The Head's Allowance"
calyver_harem_authority.1001.desc: "[hp_keeper.GetFirstName] has cut the allowance of the Head of the Harem without telling [hp_head.GetHerHim]. [hp_head.GetFirstName] found out today, and wants the full amount back.\n\n[hp_keeper.GetFirstName] says that the rest of the household needs the money more, and that the $hp_harem_keeper_court_position$ decides who gets what."
calyver_harem_authority.1001.third: "\n\nBoth of them say that part of the money was meant for [hp_third.GetFirstName], who has not sided with either."
calyver_harem_authority.1001.a: "Give the Head the full allowance back."
calyver_harem_authority.1001.b: "The Keeper decides who gets what."
calyver_harem_authority.1001.c: "Give back half of it."
calyver_harem_authority.1001.d: "Settle it between yourselves."
```

**B, through what people say**
```
calyver_harem_authority.1001.t: "The Head's Allowance"
calyver_harem_authority.1001.desc: ""I was given less money than usual, and nobody told me why," [hp_head.GetFirstName] says. "I want the rest of it."\n\nYou send for [hp_keeper.GetFirstName], who does not deny it. "Others in the household were going short, so I gave it to them. That is what a Keeper is for.""
calyver_harem_authority.1001.third: "\n\n"Some of it went to [hp_third.GetFirstName]," [hp_keeper.GetFirstName] adds. [hp_head.GetFirstName] says that [hp_third.GetFirstName] was already being looked after."
calyver_harem_authority.1001.a: "Pay the Head the rest of it."
calyver_harem_authority.1001.b: "The Keeper had the right to do it."
calyver_harem_authority.1001.c: "The Head gets half of it back."
calyver_harem_authority.1001.d: "I leave this to the two of you."
```

**C, livelier**
```
calyver_harem_authority.1001.t: "The Head's Allowance"
calyver_harem_authority.1001.desc: "There was shouting outside the storeroom this morning. [hp_head.GetFirstName] had sent for the usual allowance and received much less. [hp_keeper.GetFirstName] had cut it without a word to anyone.\n\nNow they are both in front of you. [hp_head.GetFirstName] wants the money today. [hp_keeper.GetFirstName] says the others should not go short so that the Head can have more."
calyver_harem_authority.1001.third: "\n\n[hp_third.GetFirstName] was there too. Both of them asked [hp_third.GetFirstName] to agree with them, and got no answer."
calyver_harem_authority.1001.a: "Pay the Head what is owed."
calyver_harem_authority.1001.b: "The cut stays. The Keeper handles the money."
calyver_harem_authority.1001.c: "Pay half of it, and stop shouting."
calyver_harem_authority.1001.d: "Settle it yourselves, and do it quietly."
```

**Recommended: A.** It is the shortest, it holds at any spending level, and each answer can be understood without the tooltip.

---

## 1002 The Visiting Roster

**What is off**

- "Roster": modern, as you suspected. So is "put in charge of the list".
- "Someone has to decide who comes to see you, and when.": explains the system before anything has happened. Start with what happened.
- "giving the best places to friends": unclear. Places at table, rooms, or places on the list?
- "has stayed out of the quarrel so far": the same phrase as in three other events.
- "Today they argued about it in front of the servants.": fine.
- Answer c, "The Head picks the names, the Keeper picks the days.": good. One word shorter below.

**A, plainest**
```
calyver_harem_authority.1002.t: "Who May See You"
calyver_harem_authority.1002.desc: "[hp_head.GetFirstName] and [hp_keeper.GetFirstName] have each been making a list of who comes to see you, and the two lists are not the same. Today someone was invited by one of them and sent away by the other.\n\nThey have asked you to choose one list and tell the servants to ignore the other."
calyver_harem_authority.1002.third: "\n\nThe person sent away was [hp_third.GetFirstName], who has nothing to do with the quarrel."
calyver_harem_authority.1002.a: "Use the Head's list."
calyver_harem_authority.1002.b: "Use the Keeper's list."
calyver_harem_authority.1002.c: "The Head picks the names, the Keeper the days."
calyver_harem_authority.1002.d: "Settle it between yourselves."
```

**B, through what people say**
```
calyver_harem_authority.1002.t: "Who May See You"
calyver_harem_authority.1002.desc: ""I decide who visits you, and then [hp_keeper.GetFirstName] changes it," [hp_head.GetFirstName] complains.\n\n"Because it is always the same few people," [hp_keeper.GetFirstName] says. "The others keep asking me when it will be their turn. What am I supposed to tell them?""
calyver_harem_authority.1002.third: "\n\n[hp_third.GetFirstName] was told to come today, and then told not to. "I would only like to know which it is," [hp_third.GetFirstName] says."
calyver_harem_authority.1002.a: "The Head decides who comes."
calyver_harem_authority.1002.b: "Tell them to ask the Keeper."
calyver_harem_authority.1002.c: "The Head chooses who. The Keeper chooses when."
calyver_harem_authority.1002.d: "Work it out without me."
```

**C, livelier**
```
calyver_harem_authority.1002.t: "Two Visitors"
calyver_harem_authority.1002.desc: "You were expecting one visitor this evening, and two came. [hp_head.GetFirstName] had sent one of them and [hp_keeper.GetFirstName] the other. The servants did not know which of the two to let in.\n\n[hp_head.GetFirstName] says that this is for the Head to arrange. [hp_keeper.GetFirstName] says that [hp_head.GetFirstName] only ever sends friends."
calyver_harem_authority.1002.third: "\n\nOne of the two was [hp_third.GetFirstName], who got tired of waiting and left."
calyver_harem_authority.1002.a: "The Head decides who comes to see me."
calyver_harem_authority.1002.b: "Leave it to the Keeper from now on."
calyver_harem_authority.1002.c: "The Head picks the names, the Keeper the days."
calyver_harem_authority.1002.d: "Agree on it yourselves. I want one visitor."
```

**Recommended: C, with answer d from B.** You can see at once why it matters to you. C's own d could be mistaken for a compromise. In full:
```
calyver_harem_authority.1002.t: "Two Visitors"
calyver_harem_authority.1002.desc: "You were expecting one visitor this evening, and two came. [hp_head.GetFirstName] had sent one of them and [hp_keeper.GetFirstName] the other. The servants did not know which of the two to let in.\n\n[hp_head.GetFirstName] says that this is for the Head to arrange. [hp_keeper.GetFirstName] says that [hp_head.GetFirstName] only ever sends friends."
calyver_harem_authority.1002.third: "\n\nOne of the two was [hp_third.GetFirstName], who got tired of waiting and left."
calyver_harem_authority.1002.a: "The Head decides who comes to see me."
calyver_harem_authority.1002.b: "Leave it to the Keeper from now on."
calyver_harem_authority.1002.c: "The Head picks the names, the Keeper the days."
calyver_harem_authority.1002.d: "Work it out without me."
```

---

## 1003 A Rising Star (with the new compromise answer)

**What is off**

- "A Rising Star": a metaphor. "The Head's Place" is what the event is about.
- "You have grown fond of [star], and the whole harem has noticed.": a stock opening, and possibly untrue. The event only checks that the other consort's favor is no more than 25 below the Head's. If the Head's favor is low, you may not be fond of either.
- "[Keeper] does not seem to mind.": hints at something the player needs to know. The Keeper gains 4 authority from answer b, and the text never says why. Say that the Keeper is on the other consort's side.
- "has already been given a better room": by whom? It should be the Keeper.
- "My primary spouse runs this harem, and that will not change.": 11 words, and "primary spouse" is a game term nobody would say.
- "so be it": old-fashioned drama.
- "Leave me out of this.": fine.
- **The planned answer, "There is room for both of them.":** a saying, and it does not answer the question. The Head is afraid of losing the place, and there is only one. It could also be heard as support for the other consort. Say what each of them keeps.

**A, plainest**
```
calyver_harem_authority.1003.t: "The Head's Place"
calyver_harem_authority.1003.desc: "[rising_star.GetFirstName] is now about as close to you as [hp_head.GetFirstName] is. [hp_head.GetFirstName] is afraid that [rising_star.GetFirstName] will become Head instead, and asks you to rule it out.\n\n[hp_keeper.GetFirstName] would like to see it happen, and has given [rising_star.GetFirstName] a better room."
calyver_harem_authority.1003.a: "[hp_head.GetFirstName] will stay Head."
calyver_harem_authority.1003.b: "Let [rising_star.GetFirstName] try for the place."
calyver_harem_authority.1003.c: "[hp_head.GetFirstName] stays Head. [rising_star.GetFirstName] keeps the room."
calyver_harem_authority.1003.d: "Leave me out of this."
```

**B, through what people say**
```
calyver_harem_authority.1003.t: "The Head's Place"
calyver_harem_authority.1003.desc: ""[rising_star.GetFirstName] has a better room now, and sits next to you at dinner," [hp_head.GetFirstName] says. "Am I going to lose my place?"\n\nBoth were arranged by [hp_keeper.GetFirstName], who is quite open about it. "I like [rising_star.GetFirstName], and so do you. I think [rising_star.GetFirstName] would make a good Head.""
calyver_harem_authority.1003.a: "Nobody is taking your place, [hp_head.GetFirstName]."
calyver_harem_authority.1003.b: "The Keeper may be right about [rising_star.GetFirstName]."
calyver_harem_authority.1003.c: "You keep your place. [rising_star.GetFirstName] keeps the room."
calyver_harem_authority.1003.d: "I am staying out of this."
```

**C, livelier**
```
calyver_harem_authority.1003.t: "A New Seat at Dinner"
calyver_harem_authority.1003.desc: "At dinner tonight, [rising_star.GetFirstName] was sitting right next to you. That was [hp_keeper.GetFirstName]'s idea. [hp_head.GetFirstName] watched the two of you and hardly ate.\n\nAfter the meal, [hp_head.GetFirstName] came to ask you whether [rising_star.GetFirstName] is going to be the next Head. [hp_keeper.GetFirstName] has been telling people so."
calyver_harem_authority.1003.a: "No. You are the Head."
calyver_harem_authority.1003.b: "Perhaps. I would not mind it."
calyver_harem_authority.1003.c: "No, but [rising_star.GetFirstName] can keep the seat."
calyver_harem_authority.1003.d: "Do not ask me to choose."
```

**Recommended: C.** The Head asks a direct question, and all four answers reply to it. The Keeper's part is clear too. If C is one scene too many beside 1002, use B.

---

## 1004 The New Keeper

**What is off**

- "has been Keeper for less than a year": **can be false.** The months are counted on the ruler (`hp_auth_keeper_months`), so the count starts at 0 again for a new ruler. If your heir keeps an old Keeper, someone with twenty years of service is called new. The event also fires at exactly 12 months.
- "You are new here.": **can be false** for a kinswoman who has lived at court all her life. "New to the work" is safer.
- "I chose [him].": **can be false** if you inherited the Keeper.
- "is not making it easy": hints. The next sentence already says what the Head does, so cut it.
- "by now the servants ask [her] first, whatever the Keeper tells them": two ideas in one clause, and hard to follow.
- "whether you still stand behind [him]": a figure of speech. "Whether you support" is enough.
- "who has stayed out of it so far": repeated from the other events.
- "Give each other some time.": fine.

**A, plainest**
```
calyver_harem_authority.1004.t: "The New Keeper"
calyver_harem_authority.1004.desc: "[hp_keeper.GetFirstName] is still new to the work of a $hp_harem_keeper_court_position$, and [hp_head.GetFirstName] often cancels the Keeper's orders. The servants no longer know whom to obey.\n\n[hp_keeper.GetFirstName] asks you to tell them. [hp_head.GetFirstName] says that the orders were mistakes, and that somebody had to correct them."
calyver_harem_authority.1004.third: "\n\nThe last of these orders was about [hp_third.GetFirstName], who has not sided with either of them."
calyver_harem_authority.1004.a: "Tell them to obey the Head."
calyver_harem_authority.1004.b: "Tell them the Keeper's orders stand."
calyver_harem_authority.1004.c: "Give each other some time."
calyver_harem_authority.1004.d: "Settle it between yourselves."
```

**B, through what people say**
```
calyver_harem_authority.1004.t: "The New Keeper"
calyver_harem_authority.1004.desc: ""I give an order in the morning, and by the evening [hp_head.GetFirstName] has cancelled it," [hp_keeper.GetFirstName] tells you. "Am I the Keeper or not?"\n\n[hp_head.GetFirstName] does not deny it. "Anyone new to the work should ask me before changing things. Nobody asked me.""
calyver_harem_authority.1004.third: "\n\n"This time it was about [hp_third.GetFirstName]," [hp_keeper.GetFirstName] says. [hp_third.GetFirstName] would rather not be part of it."
calyver_harem_authority.1004.a: "The Head is right. Ask first."
calyver_harem_authority.1004.b: "You are the Keeper. Your orders stand."
calyver_harem_authority.1004.c: "Be patient with each other."
calyver_harem_authority.1004.d: "That is for the two of you to settle."
```

**C, livelier**
```
calyver_harem_authority.1004.t: "The New Keeper"
calyver_harem_authority.1004.desc: "The servants have carried the same chest up and down the stairs all morning. [hp_keeper.GetFirstName] wants it in the storeroom, and [hp_head.GetFirstName] keeps sending it back.\n\nIt is not really about the chest. [hp_keeper.GetFirstName] is new to the work and wants to be obeyed. [hp_head.GetFirstName] does not think a new Keeper should be changing things yet."
calyver_harem_authority.1004.third: "\n\nThe chest belongs to [hp_third.GetFirstName], who does not care where it goes as long as it stays there."
calyver_harem_authority.1004.a: "Leave it where the Head wants it."
calyver_harem_authority.1004.b: "Put it where the Keeper wants it."
calyver_harem_authority.1004.c: "Leave it for today, and be patient."
calyver_harem_authority.1004.d: "I have no opinion about the chest."
```

**Recommended: B.** The Keeper's question is what the event is about, and answers a and b reply to it directly. C is fun once, but the event can come back with every new Keeper, and its answers talk about the chest instead of who gives the orders.

---

## 1005 In the Head's Name (with the new compromise answer)

**What is off**

- "until [Head] is back" and "Nothing changes until the Head is back.": **False in play** when the Head is ill or wounded and lying in the next room.
- "The Head's friends are angry about it.": **can be false.** The Head may have no backers at all. Let the Head be the one who complains. That works in person or by letter.
- "Settle it between yourselves.": odd, because the Head is ill or away and not standing in front of you.
- "Someone has to be in charge.": modern, repeats the Keeper's own argument from the description, and does not say who.
- "cannot see to the harem at the moment": a little stiff, but right to leave the reason open. "Cannot run the harem for now" is plainer.
- "In the Head's Name", "Nobody asked [him] to.": fine.
- **The planned answer, "Write to the Head before anything important.":** wrong when the Head is ill at home. "Ask" fits every case.

**A, plainest**
```
calyver_harem_authority.1005.t: "In the Head's Name"
calyver_harem_authority.1005.desc: "[hp_head.GetFirstName] cannot run the harem for now, so [hp_keeper.GetFirstName] has been giving orders in [hp_head.GetHerHis] name. [hp_head.GetFirstName] never agreed to this, and has complained to you.\n\n[hp_keeper.GetFirstName] says that there is something to decide every day, and that most of it cannot wait."
calyver_harem_authority.1005.third: "\n\nOne of the orders was about [hp_third.GetFirstName], who has not sided with either of them."
calyver_harem_authority.1005.a: "No more orders in the Head's name."
calyver_harem_authority.1005.b: "The Keeper gives the orders for now."
calyver_harem_authority.1005.c: "Ask the Head before anything important."
calyver_harem_authority.1005.d: "That is between you and the Head."
```

**B, through what people say**
```
calyver_harem_authority.1005.t: "In the Head's Name"
calyver_harem_authority.1005.desc: "A servant asks you whether [hp_keeper.GetFirstName]'s orders count. [hp_keeper.GetFirstName] has been telling everyone that they come from [hp_head.GetFirstName], who cannot run the harem for now.\n\n"I never said any of that," [hp_head.GetFirstName] tells you. [hp_keeper.GetFirstName] says, "Somebody had to decide, and they would not have listened to me.""
calyver_harem_authority.1005.third: "\n\nThe servant is asking because of [hp_third.GetFirstName]. One of the orders was about [hp_third.GetFirstName]."
calyver_harem_authority.1005.a: "They do not count. Wait for the Head."
calyver_harem_authority.1005.b: "They count. Do as the Keeper says."
calyver_harem_authority.1005.c: "Only the small ones. Otherwise, ask the Head."
calyver_harem_authority.1005.d: "Do not ask me. Ask the two of them."
```

**C, livelier**
```
calyver_harem_authority.1005.t: "In the Head's Name"
calyver_harem_authority.1005.desc: "Half the harem is changing rooms today. You are told that [hp_head.GetFirstName] ordered it, which is strange, because [hp_head.GetFirstName] cannot run the harem for now. The order came from [hp_keeper.GetFirstName].\n\n[hp_keeper.GetFirstName] admits it, and says that it had to be done. [hp_head.GetFirstName] has heard about it too, and wants to know who allowed it."
calyver_harem_authority.1005.third: "\n\n[hp_third.GetFirstName] is one of those who have to move."
calyver_harem_authority.1005.a: "Nobody did. Put everything back."
calyver_harem_authority.1005.b: "I did. The Keeper decides for now."
calyver_harem_authority.1005.c: "Finish it, but ask the Head next time."
calyver_harem_authority.1005.d: "That is between you and the Head."
```

**Recommended: A.** It is true in every case (ill, wounded, away), and all four answers are clear.

---

## The regency message (hp_auth_harem_regency_message_desc)

**What is off**

- "held the harem in [her] hand": a metaphor, and it hides the rule. This person held at least 75 of the 100 authority.
- "held ... and now holds": wordplay on one verb.
- The title "The Harem's Regency" can stay. "A Regent from the Harem" is clearer.

**A, plainest**
```
hp_auth_harem_regency_message_desc: "[hp_auth_regent.GetShortUIName|U] had most of the authority in your predecessor's harem, and is now your regent."
```
**B, through what people say**
```
hp_auth_harem_regency_message_desc: "[hp_auth_regent.GetShortUIName|U] is your new regent. The court says that whoever ran your predecessor's harem should do it."
```
**C, livelier**
```
hp_auth_harem_regency_message_desc: "[hp_auth_regent.GetShortUIName|U] will rule for you while you are too young to do it. Your predecessor's harem already took [hp_auth_regent.GetHerHis] orders."
```
**Recommended: A.** It tells the player why this person was chosen.

---

# Part 2: planned events

Pronouns follow the example names. Dilek and Pulchera are "she" here, and the Keeper is always called "the Keeper".

## A Joint Request

**What is off**

- "which does not happen often": an aside that tells the player nothing. It is also doubtful, since this event is for two who get along.
- "guests have started to notice": fine.
- "They have already agreed on what to buy, and only need the money.": fine.
- Nothing prepares "Buy half of it". The answers themselves are good.

**A, plainest**

> Dilek and the Keeper are asking you for money. The carpets and curtains in the harem are old, and they want to replace them. They have agreed on what to buy and what it will cost.
>
> If that is too much, they say, half of the rooms can wait.

- "Buy all of it."
- "Half of the rooms can wait."
- "Not this year."

**B, through what people say**

> "There is a hole in the big carpet," Dilek tells you. "Yesterday I had to stand on it so that a guest would not see."
>
> The Keeper has already asked for prices. "We both think that everything should be replaced. If you do not want to pay for all of it, please at least buy the carpets."

- "Replace everything."
- "Just the carpets."
- "It will have to wait."

**C, livelier**

> Dilek and the Keeper have spent the week going through the rooms together, and they want you to see for yourself. The carpets are worn through, and the curtains have lost their color.
>
> They have already picked out new ones. They even agree on the color. All they need from you is the money.

- "Buy all of it."
- "Buy the carpets. The curtains can wait."
- "Not this year."

**Recommended: C.** It shows that the two get along without saying so, and "Buy the carpets. The curtains can wait." makes the half choice concrete.

---

## Covering for Each Other

**What is off**

- "The Keeper says the same, in almost the same words.": makes the player work out what it means, and then the next paragraph explains it anyway.
- "You are fairly sure one of them lost it": plain and good.
- "Then that is what happened.": a clever line. It can be read as "I believe you" or as a threat.
- "Which one of you was it?": good.

**A, plainest**

> A chest of silk is missing from the stores. Dilek and the Keeper both say that it was given away as gifts, but they cannot tell you who received it.
>
> You think that one of them lost it, and that the other is helping to hide it.

- "I will leave it at that."
- "Which one of you lost it?"

**B, through what people say**

> "We gave it away," Dilek says, when you ask about a chest of silk that is missing from the stores. "As gifts," the Keeper adds. You ask who received them. Neither of them can remember.
>
> Later a servant tells you that the chest was still there last week. One of them must have lost it, and the other is helping to hide it.

- "Gifts, then. Very well."
- "Tell me the truth. Who lost it?"

**C, livelier**

> You wanted some silk for a present, but the whole chest is gone. The Keeper says that Dilek gave it away. Dilek looks surprised for a moment, and then says yes, she did.
>
> You do not believe them. It looks as if one of them has lost the chest and the other does not want you to be angry.

- "Never mind. I will find something else."
- "Which one of you lost it?"

**Recommended: B, with the answers from A.** You learn why you doubt them. In full:

> "We gave it away," Dilek says, when you ask about a chest of silk that is missing from the stores. "As gifts," the Keeper adds. You ask who received them. Neither of them can remember.
>
> Later a servant tells you that the chest was still there last week. One of them must have lost it, and the other is helping to hide it.

- "I will leave it at that."
- "Which one of you lost it?"

---

## A Favor Owed

**What is off**

- "the cooks, the food and the musicians": a list of three.
- "Dilek told you about it herself.": leaves the reader to work out why that matters. Give her a reason, for example that you had just praised her.
- "The Keeper saved the evening.": a set phrase.
- "The feast was Dilek's, and it went well.": it takes a second to see that this gives her the credit.
- "You both did well.": good. The title is fine.

**A, plainest**

> Dilek was supposed to prepare a feast and forgot about it until the day before. The Keeper got everything ready in one night, and the guests did not notice.
>
> You had praised Dilek for the feast. She has now told you that most of the work was the Keeper's.

- "You both did well."
- "Then the praise belongs to the Keeper."
- "It was still your feast, Dilek."

**B, through what people say**

> "You should not be thanking me," Dilek says, when you tell her how good the feast was. "I forgot about it until the day before. The Keeper was up all night getting it ready."
>
> "It was only one night," the Keeper says. "She would have done the same for me."

- "Then I thank you both."
- "Then I should be thanking the Keeper."
- "I still want to thank you, Dilek."

**C, livelier**

> The feast went well, but it nearly did not happen. Dilek had forgotten about it until the day before. The Keeper woke the cooks in the middle of the night and sent people out to find food.
>
> Dilek tells you all this the next morning, and can laugh about it now. The Keeper is still half asleep.

- "Well done, both of you."
- "The Keeper did the work. Well done."
- "Dilek, it was a good feast."

**Recommended: B.** Dilek has a reason to tell you, and the three answers simply say whom you thank.

---

## The Balance Shifts (the Keeper's version)

**What is off**

- "The Balance Shifts": abstract, and it sounds like a game message. "Whom They Listen To" is plain and fits either leader.
- "carried out late, if at all": a little bookish.
- "The Keeper has started to enjoy it.": a hint, and it makes the Keeper look bad before you have chosen.
- Nobody asks you anything, so the answers reply to no one. Two of them are spoken to the Keeper, who is not said to be there.
- "Be generous. You still have to live together.": a small sermon.
- "It is none of my business.": fine.

**A, plainest**

> People in the harem now listen to the Keeper more than to Dilek. When Dilek gives an order, they ask the Keeper whether to follow it.
>
> The Keeper has come to tell you about it before Dilek does, and wants to know if you mind.

- "No, but be kind to Dilek."
- "No. You have earned it."
- "That is for you and Dilek to sort out."

**B, through what people say**

> "I asked for the rooms to be cleaned two days ago," Dilek says. "Nothing happened until the Keeper asked for it too."
>
> The Keeper is standing next to her. "It is true, they come to me now. I did not tell them to."

- "Then tell them to listen to Dilek too."
- "They come to you because you do well."
- "I will not tell them whom to listen to."

**C, livelier**

> You ask a servant for more wine, and the servant goes to ask the Keeper if there is any. Dilek is sitting right there. Not long ago, the servant would have asked her.
>
> Dilek says nothing, but she has noticed. So has the Keeper, who looks pleased and is waiting to see what you will say.

- "Keeper, do not make this hard for Dilek."
- "Good. The Keeper knows these things best."
- Say nothing.

**Recommended: A.** The Keeper asks a question and all three answers reply to it. It also turns around cleanly: for the Head's version, swap the two names. The new title "Whom They Listen To" goes with all three.

---

## The Accusation (the Head's version)

**What is off**

- This is one of the better ones: concrete, and each side gets a sentence.
- "has been looking for an excuse for months": **can be false** when the Keeper or the Head is new.
- "Bring me proof.": your own intrigue decides, so you should be the one who looks into it.
- "I will not hear this again.": a little grand. "I do not want to hear any more of this" is how someone would say it.

**A, plainest**

> Dilek says that the Keeper opens the harem's letters and reads them. She shows you one with a broken seal.
>
> The Keeper says that the seal was already broken when the letter came, and that Dilek only wants to make trouble. There were no witnesses.

- "I believe Dilek."
- "I will find out who is lying."
- "I do not want to hear any more."

**B, through what people say**

> "Look at the seal," Dilek says, and gives you a letter. "The Keeper has opened it. Our letters are being read before we get them."
>
> "It was broken when it came," the Keeper says. "Ask her why she waited until you were here to complain about it."

- "I believe Dilek."
- "I will look into it myself."
- "That is enough, both of you."

**C, livelier**

> A letter came for Dilek today, and the seal was broken. She went straight to the Keeper with it, and soon the whole harem could hear them arguing.
>
> Dilek says it is not the first letter the Keeper has opened. The Keeper says that seals break on the road, and that Dilek knows this very well.

- "Dilek is right. The Keeper read it."
- "I will find out what happened to it."
- "No more arguing about letters."

**Recommended: B, with the answers from A.** Neither of them sounds guiltier than the other, which matters because the game decides who lied. In full:

> "Look at the seal," Dilek says, and gives you a letter. "The Keeper has opened it. Our letters are being read before we get them."
>
> "It was broken when it came," the Keeper says. "Ask her why she waited until you were here to complain about it."

- "I believe Dilek."
- "I will find out who is lying."
- "I do not want to hear any more."

---

## Him or Me (the Head's version)

**What is off**

- "Him or Me": a line from a play, and it needs a second title for the other gender. "One of Them Has to Go" works for everyone.
- "one of them has to go": as a sentence this promises too much. If you keep the Keeper, Dilek does not leave. Let her ask for the dismissal instead of threatening. In the title it is only a figure of speech.
- "She has clearly thought about it for some time.": hinting. Show it, or leave it out.
- "cannot work with the Keeper": slightly modern. "Cannot run the harem with the Keeper" is better.
- All three answers are good. The third could lose "Learn to live with it", which is a set phrase.

**A, plainest**

> Dilek has asked you to dismiss the Keeper. She says that the two of them argue every day, and that they cannot run the harem together any longer.
>
> She has not told the Keeper that she is asking for this. She would like an answer today.

- "The Keeper is dismissed."
- "The Keeper stays."
- "You both stay. Stop arguing."

**B, through what people say**

> "Please send the Keeper away," Dilek says, once the two of you are alone. You ask her what has happened.
>
> "Nothing new. We cannot agree on anything, and we have both stopped trying. I do not think it will get better, and I do not think you can change that by talking to us."

- "Then the Keeper goes."
- "No. The Keeper stays."
- "Nobody is leaving. Try again."

**C, livelier**

> Dilek waits until everyone else has left, and then asks you to send the Keeper away. They argued again this morning, this time about firewood.
>
> "If it is not the firewood, it is something else," she says. "I am tired of it, and I do not want to go on like this."

- "Then the Keeper goes."
- "The Keeper stays."
- "Nobody is leaving. You will have to manage."

**Recommended: C.** The firewood makes the quarrel believable, and Dilek sounds tired rather than dramatic.

---

## A Truce

**What is off**

- "Half the harem no longer speaks to the other half": too neat, and **can be false** in a harem of three or four people.
- "the children have started to take sides too": **can be false.** There may be no children.
- "sit Dilek and the Keeper down at one table": a figure of speech. Say that she wants them to talk.
- "Tell them I expect them to listen." and "Try, but leave me out of it.": both good.
- "Let them fight.": fine.

**A, plainest**

> Pulchera wants to help Dilek and the Keeper make peace. She has asked them both to meet her and talk about it, and neither has said yes.
>
> She thinks they would come if they knew that you wanted it. She asks if she may tell them so.

- "Tell them I expect them to listen."
- "Try, but leave me out of it."
- "Let them fight."

**B, through what people say**

> "Whenever I talk to Dilek, the Keeper wants to know what we said," Pulchera tells you. "And when I talk to the Keeper, Dilek does. I would like to get them both in one room and end this."
>
> You ask if they will listen to her. "To me? Perhaps not. To you they would."

- "Then tell them that I sent you."
- "Try it, but without my name."
- "It is not worth the trouble."

**C, livelier**

> Dilek and the Keeper both invited Pulchera to dinner yesterday, at the same hour. She stayed in her room and ate alone, and this morning she came to see you.
>
> She wants to make the two of them talk to each other, and she is willing to do it herself. It would be easier if she could say that you had asked for it.

- "Say that I asked for it."
- "Do it, but leave me out of it."
- "No. Let them fight."

**Recommended: A.** It explains both the cost and the better odds of the first answer, and it is true in a harem of any size. The three answers can stay as you planned them.

---

## The Complaint: Favoritism

**What is off**

- "Pulchera has had enough.": a stock opening.
- "The best rooms, the gifts and your evenings": a list of three. One example is more convincing.
- "She asks if you know what is being done in your name.": the most theatrical line of the planned texts.
- "I trust them to run it.": who is "them"? Use the name.
- "This stops now.": good. "I will see that you are looked after.": good.

**A, plainest**

> Pulchera has come to complain about Dilek. She says that Dilek gives the good rooms and most of the gifts to her own friends, and that the others get what is left.
>
> She is not one of Dilek's friends. She would like you to do something about it.

- "I will put a stop to it."
- "I will see that you are looked after."
- "I trust Dilek to run the harem."

**B, through what people say**

> "I have been asking Dilek for another room since the roof began to leak," Pulchera says. "She told me that there was none. Then she gave one to a friend of hers."
>
> You ask if this has happened before. "It happens to everyone who is not her friend. You can ask the others."

- "From now on she treats everyone the same."
- "I will find you a better room."
- "I trust Dilek to run the harem."

**C, livelier**

> A merchant's gifts for the harem were handed out yesterday. Today you notice that Dilek and her friends are all wearing new bracelets, and that Pulchera is not.
>
> You ask her about it. She says that Dilek handed them out, and that it is the same with the rooms. She had not wanted to complain, but since you ask, she does not think it is fair.

- "Nor do I. This has to end."
- "I will give you a bracelet myself."
- "Dilek may give them to whomever she likes."

**Recommended: B, with the first answer from the plan.** One leaking roof says more than the list did. "This stops now." is shorter and fits. In full:

> "I have been asking Dilek for another room since the roof began to leak," Pulchera says. "She told me that there was none. Then she gave one to a friend of hers."
>
> You ask if this has happened before. "It happens to everyone who is not her friend. You can ask the others."

- "This stops now."
- "I will find you a better room."
- "I trust Dilek to run the harem."

---

## The Complaint: Tight Purse

**What is off**

- "her winter coat": **wrong in many places.** A harem in Arabia, India or West Africa has no winter coats, and the event can come in summer. Use a robe.
- "the same one she had last year": a one-year-old coat is not hardship. It should be worn out.
- "The Keeper's friends all have new ones.": a neat closing line. The fact is needed, so put it in the middle or let Pulchera say it.
- The title is a set phrase. If the player sees only "The Complaint", that is fine.

**A, plainest**

> Pulchera says that the Keeper is giving most of the harem too little. She has asked twice for a new robe, and was told both times that there was no money.
>
> The Keeper's friends did get new robes. Pulchera would like to know why there was money for them.

- "This stops now."
- "I will see that you are looked after."
- "I trust the Keeper with the money."

**B, through what people say**

> "I have mended this sleeve three times," Pulchera says, and shows you. "The Keeper says there is no money for a new robe. But two of the Keeper's friends were given one last week."
>
> She has spoken to some of the others. "They were told the same as I was."

- "The Keeper will share it out fairly."
- "You will have a new robe."
- "If the Keeper says no, it is no."

**C, livelier**

> You find Pulchera mending an old robe that is hardly worth mending. You ask why she does not get a new one.
>
> She did ask, she says, but the Keeper told her that there was no money left. She believed it until she saw that the Keeper's friends had new robes. She has asked the others, and they were told the same as she was.

- "I will make the Keeper stop this."
- "Leave that. I will get you a new one."
- "The Keeper knows what we can afford."

**Recommended: C, with the last answer from A.** It is the counterpart to Favoritism but does not look like it: there Pulchera comes to you, here you find her. In full:

> You find Pulchera mending an old robe that is hardly worth mending. You ask why she does not get a new one.
>
> She did ask, she says, but the Keeper told her that there was no money left. She believed it until she saw that the Keeper's friends had new robes. She has asked the others, and they were told the same as she was.

- "This stops now."
- "I will get you a new one."
- "I trust the Keeper with the money."

---

# Part 3: patterns across all the texts

**1. The same skeleton every time.** Most texts go: X did something. Y is unhappy. X answers that. They have come to you. The recommended set breaks this up:

| Event | How it opens |
|---|---|
| 1001 | what the Keeper did |
| 1002 | two visitors at your door |
| 1003 | at dinner |
| 1004 | the Keeper complains to you |
| 1005 | the Head cannot run the harem |
| A Joint Request | the two of them, working together |
| Covering for Each Other | Dilek answers your question |
| A Favor Owed | Dilek answers your thanks |
| The Balance Shifts | how people behave now |
| The Accusation | Dilek hands you a letter |
| One of Them Has to Go | Dilek waits until you are alone |
| A Truce | what Pulchera wants |
| Favoritism | Pulchera complains to you |
| Tight Purse | you find Pulchera mending a robe |

Five of these open with someone speaking (1004, Covering, A Favor Owed, The Accusation, Favoritism), and Favoritism and 1004 are close in shape. If that is too many, use A for Favoritism or for Covering.

**2. "Has come to see you / has come to ask".** It is in 1002, 1004 and the Joint Request, and nearly in Him or Me. Use it at most twice in the whole set. Otherwise start with the person already speaking.

**3. "Has not taken a side so far / has stayed out of it so far".** All four third-person lines end with it. Say it only where nothing else shows it (1001 and 1005). In 1002 and 1004, what the person does is enough.

**4. "Settle it between yourselves."** Four times in five events. Keep it once, in 1001. Elsewhere: "Work it out without me." (1002), "Do not ask me to choose." (1003), "That is for the two of you to settle." (1004), "That is between you and the Head." (1005). They all still say that you are staying out of it.

**5. "X says that ..., and that ...".** The double "that" clause is in 1001, Him or Me and The Accusation, and it is what makes a text sound like a report. Use one per event at most, or turn one side into direct speech.

**6. The short closing sentence that lands a point.** "Nobody asked him to." "The Keeper has started to enjoy it." "The Keeper's friends all have new ones." "Dilek told you about it herself." This is the touch most likely to be what you keep noticing. End on what someone wants from you, or on an ordinary fact.

**7. Lists of three.** "The cooks, the food and the musicians", "the best rooms, the gifts and your evenings". One or two things are enough.

**8. Hints instead of statements.** "Does not seem to mind", "in almost the same words", "is not making it easy", "has clearly thought about it". If the player needs to know it, say it.

**9. Answers that reply to nothing.** In The Balance Shifts and A Favor Owed nobody asks you anything. End the description with a question or a request where you can. The answers then become shorter by themselves.

**10. Set phrases.** Purse strings, rising star, saved the evening, stand behind, held in hand, room for both, him or me. Most are in titles, so changing the titles removes half of them.

---

# Part 4: unclear or wrong in play

**Existing events**

1. **1001, spending.** The Keeper blames high spending, but you set it, and the event is likelier when it is None or Low. Fixed in all three versions.
2. **1001, answer c.** "I will pay the difference myself" takes prestige and no gold. Change the text (done above) or the cost.
3. **The third person and the winner.** Whoever wins gets "Stood up for me in the harem" from the third person, and the loser gets "Was against me". So the third-person line must never show one side harming them. Only 1001 breaks this now. Remember it for new events.
4. **1004 after a succession.** The Keeper's months are counted on the ruler, so an heir who keeps an old Keeper may see "The New Keeper". I read this in the code and did not test it, and I did not confirm that a Keeper normally stays on after a succession. All three versions still call the Keeper new, so the wording cannot fix this. The event would need a check, for example that you have ruled for longer than the Keeper has served.
5. **1005, "back".** Wrong for a Head who is ill or wounded. Fixed.
6. **1005, "the Head's friends".** The Head may have no backers. 1002 also mentions friends, but only as something the Keeper claims, so it holds.
7. **1003, "fond of".** The test compares the two consorts with each other and not with a fixed level.
8. **Where you are.** I found no check in these events that you are at home, so scenes such as a dinner or a visitor in the evening may appear while you are travelling, at war or imprisoned. The current texts have the same problem ("They have both come to you"). A check for that would be safer than vaguer texts.
9. **The third person may be kin.** Adult relatives in the household can be undecided too, so avoid anything that suggests a night with you. "Visitor this evening" in 1002 C is as far as I would go. If that is too close, write "today" instead of "this evening".

**Planned events**

10. **Covering for Each Other.** The player cannot know which one is at fault before asking. The tooltip should say that one of them will lose authority, and the result should name who it was.
11. **The Accusation, the Keeper's version.** Swapping the names in B works only if the letter was the Keeper's or passed through the Keeper's hands. It may be easier to give the Keeper another accusation, such as money missing from the stores.
12. **The Accusation, your intrigue.** The plan does not say what happens if you find nothing. It needs a result text for that case.
13. **Him or Me, the Keeper's version.** The Head can be your spouse, mother or sister and cannot be dismissed like an official. What does agreeing do? The Keeper could ask to be released instead, but then it is a different event.
14. **Him or Me, the cost.** Dismissing a Keeper normally costs prestige, more if they hold much authority. The answer should say whether that applies here.
15. **A Truce.** Do not mention children or "half the harem" unless the event checks for them.
16. **The Complaint, "This stops now."** The abuse ends for a year only. The tooltip should say so, because the text sounds permanent.
17. **Tight Purse at None or Low spending.** The Keeper's excuse that there is no money is then partly your own doing. Either require at least Medium spending, or accept that the player may find it unfair.
18. **"The Keeper" in answers.** It is clear in English, but translators will need to know that the Keeper can be a man or a woman. The game's name commands are safer where a language needs a gender.
