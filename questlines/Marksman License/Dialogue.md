# Dialogue - Marksman License

> Generated from the live CustomNPCs data at main-repository revision `962d385`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## TESTING - Chapter 1

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/235.json -->
**Dialogue ID:** `235`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

*No text is currently configured.*

> Starts quest: **Step 1: Finding the Museum** (`60`).

**Player Input Options**

* *No player options are configured.*

---

## p1.1 - Welcome back

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/237.json -->
**Dialogue ID:** `237`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**Availability**

* Quest **Your Personal Defense Permit** (`59`) must be finished (After).
* Quest **Step 5: Return to Marcus Eldridge** (`64`) must be not finished (Before).

**NPC Text**

Ah, I see you're back. What brings you here today? Still looking to expand your skills, or is there something else on your mind?

**Player Input Options**

* I'm interested in obtaining the Marksmanship License. — opens **p1.2 - Marksmanship License Presentation** (`238`)

---

## p1.2 - Marksmanship License Presentation

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/238.json -->
**Dialogue ID:** `238`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Ah, the Marksmanship License—ML for short. It's a step up from the PDP and requires a steady hand and sharp focus. Since you've already got your PDP, you're eligible to start the process.

First things first, you'll need to visit the War Museum at the Gramados Arsenal Factory. It's a place rich in history, and it will give you a solid understanding of the legacy and responsibilities that come with being a marksman. The curator there, Evelyn Marston, is well-versed in everything you'll need to know. Talk to her, and she'll guide you through the museum. Once you're done, she'll provide a recommendation letter to bring back to me.

Complete that, and we'll talk about the next steps. Ready to get started?

> Starts quest: **Step 1: Finding the Museum** (`60`).

**Player Input Options**

* Yes!

---

## TESTING - Chapter 2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/250.json -->
**Dialogue ID:** `250`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

*No text is currently configured.*

> Starts quest: **Step 1: Finding the Marksman’s Lodge** (`66`).

**Player Input Options**

* *No player options are configured.*

---

## p2.1 - recommendation letter from museum

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/251.json -->
**Dialogue ID:** `251`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**Availability**

* Quest **Step 4: Return to Curator Evelyn Marston** (`63`) must be finished (After).
* Quest **Step 1: Finding the Marksman’s Lodge** (`66`) must be not finished (Before).

**NPC Text**

Ah, @p, you're back! I hope your visit to the War Museum was enlightening. The Arsenal's legacy is something we're all very proud of here. So, what did you think?

**Player Input Options**

* It was fascinating, especially learning about the marksmen in our history. — opens **p2.2 - Asking recommendation letter** (`252`)
* It was a good reminder of the responsibilities that come with handling a firearm. — opens **p2.2 - Asking recommendation letter** (`252`)

---

## p2.2 - Asking recommendation letter

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/252.json -->
**Dialogue ID:** `252`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

I'm glad to hear that. Understanding the weight of our history and the responsibility it brings is crucial. So, did Curator Marston provide you with the recommendation letter?

**Player Input Options**

* Yes, here it is! — opens **p2.3 - Letter Reception** (`253`)

---

## p2.3 - Letter Reception

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/253.json -->
**Dialogue ID:** `253`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Excellent. With this, you're ready to move on to the next step in earning your Marksmanship License. You'll need to head over to the Marksman's Lodge and the Highland Shooting Range. It's there that you'll meet Darius Blackwood, one of the best instructors in the region. He'll guide you through the basics of aiming and shooting.

Remember, this isn't just about pulling a trigger. It's about precision, control, and respect for the weapon. Show Darius what you've learned so far, and he'll take you the rest of the way.

> Starts quest: **Step 1: Finding the Marksman’s Lodge** (`66`).

**Player Input Options**

* *No player options are configured.*

---

## p3.1 - Marksman's Lodge Completion

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/266.json -->
**Dialogue ID:** `266`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**Availability**

* Quest **Step 8: Concluding the Precision Practice** (`73`) must be finished (After).
* Quest **Step 1: Finding the Hunting Hut** (`77`) must be not finished (Before).

**NPC Text**

Ah, welcome back {player}! I see you've completed your training at the Marksman's Lodge. How did it go?

**Player Input Options**

* It went well. I've honed my skills, and Darius was a great mentor. — opens **p3.2 - transition** (`267`)

---

## p3.2 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/267.json -->
**Dialogue ID:** `267`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

That's great to hear. Darius doesn't praise just anyone, so if he's pleased with your progress, that means you're on the right track. With the basics covered, you're ready to move on to something more challenging.

**Player Input Options**

* What's next? — opens **p3.3 - transition** (`268`)

---

## p3.3 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/268.json -->
**Dialogue ID:** `268`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Next, you'll be heading into the wilderness for a real test of your marksmanship—hunting. But not just any hunt; you'll be tracking a rare and elusive creature, the White Stag. Ranger Samuel, an expert in the area, will guide you through this next stage. It's a true test of patience, skill, and precision.

**Player Input Options**

* Where can I find Ranger Samuel? — opens **p3.4 - transition** (`269`)

---

## p3.4 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/269.json -->
**Dialogue ID:** `269`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Ranger Samuel is stationed in the middle of Pinoros Forest. It's a very thick pine forest on a hill in the south of Gramados Island. You'll need to take the road that leads to the southernmost point of the island. Along the way, you'll find a small picnic stop called Pinoros Picnic Stop where you can park. From there, follow the small hiking path that leads to the Pinoros Hunting Hut. It's a wooden hut in the forest equipped with the basics for hunters—just enough to sleep, cook, and enjoy a feast with what they've hunted. That's where you'll find Ranger Samuel, ready to get you started on your next challenge.

**Player Input Options**

* I understand. I'll make my way there and prove myself. — opens **p3.5 - Get hunting!** (`270`)

---

## p3.5 - Get hunting!

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/270.json -->
**Dialogue ID:** `270`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Excellent. I'll be here when you're done, eager to hear about your progress. Safe travels, and happy hunting.

> Starts quest: **Step 1: Finding the Hunting Hut** (`77`).

**Player Input Options**

* *No player options are configured.*

---

## TESTING - Chapter 3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/282.json -->
**Dialogue ID:** `282`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

*No text is currently configured.*

> Starts quest: **Step 1: Finding the Hunting Hut** (`77`).

**Player Input Options**

* *No player options are configured.*

---

## p4.1 - Congrats on bagging the stag!

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/283.json -->
**Dialogue ID:** `283`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**Availability**

* Quest **Step 7: Deliver the Carcass** (`83`) must be finished (After).
* Quest **Step 1: Find Suncrest Estate on Farmiston Island** (`85`) must be not finished (Before).

**NPC Text**

Ah, welcome back! I've heard about your successful hunt from Ranger Samuel. Congratulations on bagging the White Stag—quite an impressive feat. Let's talk about your progress.

**Player Input Options**

* Thank you, Marcus. It was a challenge, but I managed. The stag's being prepared by the taxidermist as we speak. — opens **p4.2 - transition** (`284`)

---

## p4.2 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/284.json -->
**Dialogue ID:** `284`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Good work. The White Stag isn't easy prey. You've shown great patience, precision, and control—all traits that define a true marksman. But your journey isn't over yet. There's another challenge ahead—one that tests your skill against the best in the region.

**Player Input Options**

* What's next? — opens **p4.3 - transition** (`285`)

---

## p4.3 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/285.json -->
**Dialogue ID:** `285`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Every year, the Novskaya family hosts an exclusive shooting tournament at Suncrest Estate, their ancestral manor. It's more than just a competition—it's a tradition steeped in history. The tournament brings together marksmen from all over, and only those who can prove their worth make it to the top. This is your next step.

**Player Input Options**

* A tournament? Sounds interesting. What's the goal? — opens **p4.4 - transition** (`286`)

---

## p4.4 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/286.json -->
**Dialogue ID:** `286`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

The goal is to score high—very high. Lord Novskaya himself will provide you with a gun, and the competition includes a series of challenging shots. You'll need to bring your A-game. Not only will you be tested on precision, but on your ability to handle pressure.

**Player Input Options**

* Where exactly is Suncrest Estate? — opens **p4.5 - transition** (`287`)

---

## p4.5 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/287.json -->
**Dialogue ID:** `287`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Suncrest Estate is located on Farmiston Island, in the village of Novskaya, on the island's eastern side. To get there, take the Mirefall Bridge from Monsalac Island over to Farmiston Island. It's the first village you'll cross after the bridge. Don't miss the turn—the road to Novskaya Village is a small one on your left, just before the huge wheat farms. If you see the farms, you've gone too far.

**Player Input Options**

* Got it. Sounds like an amazing place. — opens **p4.6 - transition** (`288`)

---

## p4.6 - transition

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/288.json -->
**Dialogue ID:** `288`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

It certainly is. Once you arrive, seek out Lord Novskaya at the estate. He'll give you the details and the weapon you'll need for the tournament.

**Player Input Options**

* Sounds like a challenge, but I'm ready. — opens **p4.7 - The tournament.** (`289`)

---

## p4.7 - The tournament.

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/289.json -->
**Dialogue ID:** `289`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

I have no doubt. This tournament will be the final step before we begin your formal evaluation for the Marksmanship License. Remember, a high score will set you apart from the rest. Now go. The competition awaits.

> Starts quest: **Step 1: Find Suncrest Estate on Farmiston Island** (`85`).

**Player Input Options**

* Thanks, Marcus. I'll do my best.

---

## TESTING - Chapter 4

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/296.json -->
**Dialogue ID:** `296`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

*No text is currently configured.*

> Starts quest: **Step 1: Find Suncrest Estate on Farmiston Island** (`85`).

**Player Input Options**

* *No player options are configured.*

---

## TESTING - Chapter 6

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/304.json -->
**Dialogue ID:** `304`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

*No text is currently configured.*

> Starts quest: **Step 1: Go to Fort Harbenshire** (`100`).

**Player Input Options**

* *No player options are configured.*

---

## p6.1 - Fort Harbenshire: ML Conclusion

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/320.json -->
**Dialogue ID:** `320`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**Availability**

* Quest **Step 10: Collect the final score at any post office** (`109`) must be finished (After).
* Quest **Your Marksman License** (`112`) must be not finished (Before).

**NPC Text**

Ah, there you are {player}! I've been waiting to hear how things went at Fort Harbenshire. Got your score with you?

*opens the letter and quickly scans it*

Hmm... very good. I had a feeling you'd pull through, but it's always good to see the numbers match up with that gut instinct. You've done well. Not many make it this far, and certainly not with your consistency.

**Player Input Options**

* It was tough, especially the simulation. The robots didn't give me much breathing room. — opens **p6.2** (`321`)

---

## p6.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/321.json -->
**Dialogue ID:** `321`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

That's what it's designed for. To push you, test your limits, and see if you can handle yourself under pressure. Looks like you've passed with flying colors.

**Player Input Options**

* So what happens now? — opens **p6.3** (`322`)

---

## p6.3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/322.json -->
**Dialogue ID:** `322`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Now? Well, you've proven you've got the skill and the patience. The ML permit isn't handed out to just anyone, and you've more than earned the right to it. But there's more than just the permit at stake here. It's about trust, responsibility, and... let's not forget, reputation.

You've got a bright future ahead of you. There are a lot of folks who will be keeping an eye on your progress from here on out. This isn't the end, just the start of a bigger journey. That said, the paperwork will go through in a few days. You'll be contacted once everything is official.

**Player Input Options**

* And in the meantime? — opens **p6.4** (`323`)

---

## p6.4

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/323.json -->
**Dialogue ID:** `323`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

In the meantime, get some rest. You've earned it. You can check out a few other things on the island, maybe polish up some skills, or take care of unfinished business. But once your permit's in hand, well... let's just say the real challenges begin.

**Player Input Options**

* Sounds like I should get ready. — opens **p6.5 - Fort Harbenshire: ML Conclusion** (`324`)

---

## p6.5 - Fort Harbenshire: ML Conclusion

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/324.json -->
**Dialogue ID:** `324`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Exactly. And one last thing: people talk, especially in these parts. So, keep that reputation sharp. You never know who's watching.

Alright then, off you go. We'll be in touch soon. Don't be a stranger.


**Aftermath Mail**


Attached items:

* 1 × `variedcommodities:blueprint` — **Personal Defense Permit 锂** — The Personal Defense Permit (PDP) is issued to responsible citizens who have demonstrated the need and capacity to carry small firearms for self-defense. With rising concerns for personal safety in both urban and rural areas, this permit grants individuals the right to protect themselves while also emphasizing the importance of responsible firearm handling and compliance with Gramados laws.

**Player Input Options**

* Thanks, Marcus. I'll be ready.

---

## p5.1 - Completing the Tournament

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/325.json -->
**Dialogue ID:** `325`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**Availability**

* Quest **Step 5: Talk to Lord Novskaya to conclude the tournament** (`89`) must be finished (After).
* Quest **Step 1: Go to Fort Harbenshire** (`100`) must be not finished (Before).

**NPC Text**

Ah, welcome back {player}! I heard you performed exceptionally well in the tournament. A third-place finish is no small feat, especially with the level of competition this year!

**Player Input Options**

* Thanks, Marcus! It was intense, but I managed to hold my own. What's next on the agenda? — opens **p5.2** (`326`)

---

## p5.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/326.json -->
**Dialogue ID:** `326`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Well, now that you've proven your skills in the tournament, it's time to prepare for your final test for the Marksman License. I trust you're ready for it?

**Player Input Options**

* Absolutely! What does the final exam entail? — opens **p5.3** (`327`)

---

## p5.3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/327.json -->
**Dialogue ID:** `327`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

You'll be heading to Fort Harbenshire. Captain Adrian Falkner will oversee your exam there. You'll start with a marksmanship assessment at their shooting range, then you'll move on to a simulation where you'll need to defend an advanced combat robot, Guardian-RX, against waves of enemy robots.

**Player Input Options**

* Sounds challenging! How should I prepare? — opens **p5.4** (`328`)

---

## p5.4

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/328.json -->
**Dialogue ID:** `328`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Make sure you're familiar with your equipment. You'll be given a Dragunov for the shooting range, and then an AA-12 for the simulation. Afterward, you'll return both weapons to Captain Falkner. Remember, this test is as much about strategy as it is about shooting accuracy.

**Player Input Options**

* Got it! Is there anything else I should know before I go? — opens **p5.5 - Completing the Tournament** (`329`)

---

## p5.5 - Completing the Tournament

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/329.json -->
**Dialogue ID:** `329`
**Source group:** `PERMIT - ML - Marcus Eldridge`

**NPC Text**

Yes, just one more thing. This final exam will push you to your limits. Keep your head in the game and remember everything you've learned so far. If you have any leftover ammo or health kits from your training, you can keep them for the simulation. It might just give you the edge you need.

> Starts quest: **Step 1: Go to Fort Harbenshire** (`100`).

**Player Input Options**

* Thanks, Marcus! I appreciate the support. I'll head to Fort Harbenshire right away.

---

## Welcome

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/240.json -->
**Dialogue ID:** `240`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

Welcome to the War Museum at the Gramados Arsenal Factory! I'm Curator Evelyn Marston. We have a rich collection of historical artifacts related to the legacy of marksmanship and the military history of Gramados. Feel free to explore the exhibits in the two houses surrounding the court. Each house contains unique displays on different floors, linked by a bridge on the first floor.

**Player Input Options**

* Could you tell me more about the exhibits here? — opens **Exhibits presentation** (`241`)
* What's the history behind this museum? — opens **history of the establishment** (`242`)
* I'm here to learn about marksmanship. Can you guide me to the relevant exhibits? — opens **Ask about the quest** (`243`)
* Talk — disabled

---

## Exhibits presentation

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/241.json -->
**Dialogue ID:** `241`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

Of course! In the west house, on the ground floor, we have an exhibit dedicated to early military firearms. On the second floor, you'll find displays showcasing the evolution of artillery. The third floor features a collection of historical uniforms and gear. In the east house, the ground floor presents the history of ammunition production, while the second floor highlights significant battles in Gramados' history. The third floor houses our marksman's gallery, displaying legendary marksmanship tools and techniques.

**Player Input Options**

* *No player options are configured.*

---

## history of the establishment

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/242.json -->
**Dialogue ID:** `242`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

The War Museum was established to preserve the rich military heritage of Gramados. Originally, this site was part of the arsenal factory that played a crucial role in our nation's history. The factory still operates, though it's not open to the public. The museum was set up in the former executive residences to offer a glimpse into our military past and marksmanship legacy. It stands as a tribute to the craftsmanship and innovation that has shaped our armed forces.

**Player Input Options**

* *No player options are configured.*

---

## Ask about the quest

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/243.json -->
**Dialogue ID:** `243`
**Source group:** `Gramados Royal Arsenal Museum`

**Availability**

* Quest **Step 1: Finding the Museum** (`60`) must be finished (After).
* Quest **Step 4: Return to Curator Evelyn Marston** (`63`) must be not finished (Before).

**NPC Text**

Certainly! For marksmanship, you'll want to focus on the east house. The third floor of this building features our marksman's gallery. It showcases various tools and techniques used by some of the most renowned marksmen in Gramados' history. This section will provide valuable insights and is crucial for your understanding of marksmanship.

**Player Input Options**

* *No player options are configured.*

---

## Post-visit return

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/244.json -->
**Dialogue ID:** `244`
**Source group:** `Gramados Royal Arsenal Museum`

**Availability**

* Quest **Step 4: Return to Curator Evelyn Marston** (`63`) must be active.

**NPC Text**

Ah, I see you've taken the time to explore our exhibits. Gramados has a rich history of warfare, marksmanship, and military innovation, and it seems you've absorbed quite a bit. What did you think of the displays?

**Player Input Options**

* The exhibits were fascinating. I especially enjoyed learning about the marksmen's legacy. — opens **Post-visit satisfaction 1** (`245`)
* It was impressive to see how much history is preserved here. — dialogue
* The museum is well-curated. I appreciate the effort put into each exhibit. — dialogue

---

## Post-visit satisfaction 1

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/245.json -->
**Dialogue ID:** `245`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

I'm glad to hear that. The marksmen of Gramados have played a crucial role in shaping our history. Their precision and discipline are qualities we still hold in high regard today.

**Player Input Options**

* It was impressive to see how much history is preserved here. — opens **Post-visit satisfaction 2** (`246`)

---

## Post-visit satisfaction 2

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/246.json -->
**Dialogue ID:** `246`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

Indeed, preserving our history helps us understand where we came from and how we've evolved. It's important to keep these stories alive for future generations.

**Player Input Options**

* The museum is well-curated. I appreciate the effort put into each exhibit. — opens **Post-visit satisfaction 3** (`247`)

---

## Post-visit satisfaction 3

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/247.json -->
**Dialogue ID:** `247`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

Thank you. We work hard to ensure that every piece tells a story, and that the legacy of Gramados is honored properly.

**Player Input Options**

* I was told you might have something for me once I finished the tour? — opens **A little something for me** (`248`)

---

## A little something for me

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/248.json -->
**Dialogue ID:** `248`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

Yes, of course. You've shown a keen interest in our history, which is exactly what we hope to see in those pursuing a Marksmanship License. Here's a recommendation letter from the museum. It's a small token, but it carries significant weight in your journey. Take this to Marcus Eldridge; it will help you proceed to the next step in your training.

**Player Input Options**

* Thank you, I appreciate it. — opens **Post-visit conclusion** (`249`)

---

## Post-visit conclusion

<!-- Source: world/customnpcs/dialogs/Gramados Royal Arsenal Museum/249.json -->
**Dialogue ID:** `249`
**Source group:** `Gramados Royal Arsenal Museum`

**NPC Text**

You're quite welcome. I'm sure you'll continue to make us proud. Best of luck with the rest of your journey, and do visit again if you're ever interested in learning more about our past.

**Player Input Options**

* *No player options are configured.*

---

## p1.1 - welcome

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/254.json -->
**Dialogue ID:** `254`
**Source group:** `PERMIT - ML - Darius Blackwood`

**Availability**

* Quest **Step 1: Finding the Marksman’s Lodge** (`66`) must be finished (After).
* Quest **Step 3: Precision Practice** (`68`) must be not finished (Before).

**NPC Text**

Ah, you must be the one Marcus mentioned. @p, right? I've been expecting you. What brings you to the Lodge today?

**Player Input Options**

* I'm here to learn the basics of aiming and shooting. — opens **p1.2 - getting started on aiming** (`255`)

---

## p1.2 - getting started on aiming

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/255.json -->
**Dialogue ID:** `255`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

Good. Let's get started.

We'll start with the basics. I'll give you a training gun to use during your practice. This isn't just about hitting a target; it's about understanding the fundamentals—stance, breathing, aim, and trigger control.

Head over to the shooting range. Start with the simple targets—focus on getting comfortable with the gun and your aim. Once you've got that down, we'll move on to something a bit more challenging. I'll be here to guide you through it.

**Player Input Options**

* *No player options are configured.*

---

## t1.1 - ammo supply (shooting range)

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/256.json -->
**Dialogue ID:** `256`
**Source group:** `PERMIT - ML - Darius Blackwood`

**Availability**

* Quest **Step 2: Meeting Darius Blackwood** (`67`) must be finished (After).
* Quest **Step 7: Returning the Training Gun** (`75`) must be not finished (Before).

**NPC Text**

How's the training going? Ready for more?

**Player Input Options**

* I'm out of ammo. Could I get a new supply? — opens **t1.2** (`257`)

---

## t1.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/257.json -->
**Dialogue ID:** `257`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

No problem. I'll get you some more rounds. Just give me a moment.

> Starts quest: **Ammo Refill** (`69`).

**Player Input Options**

* Thank you! — disabled

---

## p2.1 - precision recap intro

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/258.json -->
**Dialogue ID:** `258`
**Source group:** `PERMIT - ML - Darius Blackwood`

**Availability**

* Quest **Step 3: Precision Practice** (`68`) must be finished (After).
* Quest **Step 5: Finding the Range Tower** (`71`) must be not finished (Before).

**NPC Text**

Welcome back! How did the Precision Practice go?

**Player Input Options**

* I managed to shoot 16 targets at the Highland Shooting Range. — opens **p2.2 - recap and introduction to next step** (`259`)

---

## p2.2 - recap and introduction to next step

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/259.json -->
**Dialogue ID:** `259`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

That's excellent progress. You've shown great accuracy. For the next step, I want you to test your skills with moving targets. Head over to the small hunting tower on the south-west hill from the Marksman's Lodge and shooting range. There, you'll need to shoot at animated targets that simulate more realistic conditions. This will help you adapt to dynamic shooting situations. Let me know when you're done.

**Player Input Options**

* *No player options are configured.*

---

## ch2 - concluding: start

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/260.json -->
**Dialogue ID:** `260`
**Source group:** `PERMIT - ML - Darius Blackwood`

**Availability**

* Quest **Step 7: Returning the Training Gun** (`75`) must be finished (After).
* Quest **Step 9: Return to Marcus Eldridge** (`76`) must be not finished (Before).

**NPC Text**

Ah, you've returned the training gun. Thanks for taking care of that. How did the practice go?

**Player Input Options**

* I successfully shot 16 targets at the Highland Shooting Range and then practiced on robotic dummies from the tower. — opens **ch2 - concluding: transition 1** (`262`)

---

## ch2 - concluding: transition 1

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/262.json -->
**Dialogue ID:** `262`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

Excellent work. It sounds like you're progressing well. The precision training is crucial for what's ahead.

**Player Input Options**

* I appreciate the feedback. What's next? — opens **ch2 - concluding: transition 2** (`263`)

---

## ch2 - concluding: transition 2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/263.json -->
**Dialogue ID:** `263`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

Well, for now, this concludes your training here. You've done a good job with the basics. However, getting the Marksmanship License involves more advanced steps that will require additional skill and time. You might need to return later for further evaluations.

**Player Input Options**

* Understood. What should I do next? — opens **ch2 - concluding: transition 3** (`264`)

---

## ch2 - concluding: transition 3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/264.json -->
**Dialogue ID:** `264`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

You should go back to Marcus Eldridge. He will guide you on the next chapter of your journey. Your progress here is complete for the moment.

**Player Input Options**

* Thank you, Darius. I'll head to Marcus Eldridge. — opens **ch2 - conclusion** (`265`)

---

## ch2 - conclusion

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/265.json -->
**Dialogue ID:** `265`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

Good luck with the next steps. See you around.

**Player Input Options**

* *No player options are configured.*

---

## p3.1 - the final exam, chapter 5

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/300.json -->
**Dialogue ID:** `300`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

Ah, you're here. Ready for your final challenge? This will be the culmination of everything you've learned so far.

**Player Input Options**

* I'm ready. What's the plan? — dialogue

---

## p3.2 - exam

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/301.json -->
**Dialogue ID:** `301`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

You'll be tested on two areas: standard target shooting, and the hardest part—moving targets. Each section will require focus and a steady hand.

**Player Input Options**

* What kind of gun will I be using? — dialogue

---

## p3.3 - exam

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/302.json -->
**Dialogue ID:** `302`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

For this test, you'll be using the Dragunov. It's a reliable semi-automatic sniper rifle. Powerful, accurate—perfect for the long-distance and moving target sections. Treat it well.

**Player Input Options**

* Sounds good. How do I pass? — dialogue

---

## p3.4 - exam

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/303.json -->
**Dialogue ID:** `303`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

For the standard targets, you'll need to hit at least 10 out of 12. And for the moving targets—probably the toughest—you'll need at least 7 out of 10.

**Player Input Options**

* Understood. Anything else I should know? — dialogue

---

## t2.1 - ammo supply (tower)

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/330.json -->
**Dialogue ID:** `330`
**Source group:** `PERMIT - ML - Darius Blackwood`

**Availability**

* Quest **Step 5: Finding the Range Tower** (`71`) must be finished (After).
* Quest **Step 7: Returning the Training Gun** (`75`) must be not finished (Before).

**NPC Text**

How's the training going? Ready for more?

**Player Input Options**

* I'm out of ammo. Could I get a new supply? — opens **t2.2** (`331`)

---

## t2.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Darius Blackwood/331.json -->
**Dialogue ID:** `331`
**Source group:** `PERMIT - ML - Darius Blackwood`

**NPC Text**

No problem. I'll get you some more rounds. Just give me a moment.

> Starts quest: **Ammo Refill** (`69`).

**Player Input Options**

* *No player options are configured.*

---

## p1.0 - Welcome

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/271.json -->
**Dialogue ID:** `271`
**Source group:** `PERMIT - ML - Ranger Samuel`

**Availability**

* Quest **Step 1: Finding the Hunting Hut** (`77`) must be finished (After).
* Quest **Step 3: Hunt for the Rare White Stag** (`80`) must be not finished (Before).

**NPC Text**

Ah, there you are {player}! I've been expecting you. Ready to put those skills to the test? Out here, it's just you, the wilderness, and the hunt. The White Stag is no ordinary game—legend has it that it's elusive, almost ghostly. But with the right tool, you might just be able to catch it.

**Player Input Options**

* Sounds like a real challenge. What's the plan? — opens **p1.1 - Gun presentation** (`272`)
* Can you tell me more about the area? — dialogue
* What kind of gun will I be using? — dialogue

---

## p1.1 - Gun presentation

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/272.json -->
**Dialogue ID:** `272`
**Source group:** `PERMIT - ML - Ranger Samuel`

**NPC Text**

First, you'll need the right rifle for the job. I've got something special for you—this is a Dragunov. It's a semi-automatic sniper rifle, designed for precision at medium to long range. Perfect for spotting and taking down the Stag without getting too close and spooking it. The 7.62×54mmR round packs a punch, so aim steady and make your shot count.

**Player Input Options**

* Got it. Where should I start looking? — opens **p1.2 - White stag: where?** (`273`)

---

## p1.2 - White stag: where?

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/273.json -->
**Dialogue ID:** `273`
**Source group:** `PERMIT - ML - Ranger Samuel`

**NPC Text**

The White Stag roams deep within the Pinoros Forest. You'll need to be patient and keep your eyes peeled. The dense pines can make it tricky to spot, but that's part of the challenge. Take this rifle, head into the forest, and good luck. Bring the Stag's carcass back here when you're done, and we'll get it to the taxidermist. And remember, you've only got one shot at this.

**Player Input Options**

* Understood. I won't let it slip away. — opens **p1.3 - Getting started!** (`274`)

---

## p1.3 - Getting started!

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/274.json -->
**Dialogue ID:** `274`
**Source group:** `PERMIT - ML - Ranger Samuel`

**NPC Text**

That's the spirit! Now go, and may the hunt be in your favor.

**Player Input Options**

* *No player options are configured.*

---

## t1.0 - ammo supply 1

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/275.json -->
**Dialogue ID:** `275`
**Source group:** `PERMIT - ML - Ranger Samuel`

**Availability**

* Quest **Step 3: Hunt for the Rare White Stag** (`80`) must be active.

**NPC Text**

Back already? How's the hunt going?

**Player Input Options**

* I'm out of ammo. Can I get more? — opens **t1.1 - ammo supply 2** (`276`)

---

## t1.1 - ammo supply 2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/276.json -->
**Dialogue ID:** `276`
**Source group:** `PERMIT - ML - Ranger Samuel`

**NPC Text**

No problem. Here's some more ammunition for the Dragunov. Be sure to use it wisely. The White Stag won't wait around for you.

> Starts quest: **Ammo Refill** (`79`).

**Player Input Options**

* Thanks. I'll get back to it.

---

## p2.0 - Return

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/277.json -->
**Dialogue ID:** `277`
**Source group:** `PERMIT - ML - Ranger Samuel`

**Availability**

* Quest **Step 3: Hunt for the Rare White Stag** (`80`) must be finished (After).
* Quest **Step 5: Find the Taxidermist** (`82`) must be not finished (Before).

**NPC Text**

Ah, you're back! Thanks for returning the hunting gun. I hope the hunt went well. Did you manage to track down the rare White Stag?

**Player Input Options**

* Yes, I did. It was quite a challenge, but I got it. — opens **p2.1 - Return** (`278`)

---

## p2.1 - Return

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/278.json -->
**Dialogue ID:** `278`
**Source group:** `PERMIT - ML - Ranger Samuel`

**NPC Text**

Excellent work! The White Stag is a rare and elusive creature. I'm sure it'll make for a fine trophy. I'll make sure the gun is in good shape for the next hunter.

Now that you've completed the hunt, you'll need to take the White Stag's carcass to a taxidermist to have it preserved properly. The taxidermist is located on Feldpard Island at the Truck Stop. It's on the south side of the island, right after the bridge leading to Feldpard Island.

Once you've done that, be sure to return to Marcus Eldridge at the Gramados Town Hall to report your progress and find out what comes next.

Good luck with the taxidermist, and I look forward to hearing how it all turns out.

**Player Input Options**

* Thanks for the directions. I'll head there and then report back to Marcus Eldridge.

---

## p1.0 - welcome

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Taxidermist/279.json -->
**Dialogue ID:** `279`
**Source group:** `PERMIT - ML - Taxidermist`

**Availability**

* Quest **Step 5: Find the Taxidermist** (`82`) must be finished (After).
* Quest **Step 8: Return to Marcus Eldridge** (`84`) must be not finished (Before).

**NPC Text**

Welcome to my workshop! What can I do for you today?

**Player Input Options**

* I have a White Stag carcass that needs to be preserved. Can you help with that? — opens **p1.1 - welcome** (`280`)

---

## p1.1 - welcome

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Taxidermist/280.json -->
**Dialogue ID:** `280`
**Source group:** `PERMIT - ML - Taxidermist`

**NPC Text**

Ah, a White Stag! That's quite a catch. I can certainly take care of that for you. Just hand over the carcass, and I'll get started on the preservation process.

**Player Input Options**

* Great. How long will it take to finish? — opens **p1.2 - welcome** (`281`)

---

## p1.2 - welcome

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Taxidermist/281.json -->
**Dialogue ID:** `281`
**Source group:** `PERMIT - ML - Taxidermist`

**NPC Text**

Typically, it takes a few days to properly process and mount the stag. Once it's ready, I'll send it to you by mail, so you don't have to come back here. I'll make sure it's done to the highest quality.

**Player Input Options**

* Thanks for your help.

---

## p1.1 - welcome

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/290.json -->
**Dialogue ID:** `290`
**Source group:** `PERMIT - ML - Lord Ardocor`

**Availability**

* Quest **Step 1: Find Suncrest Estate on Farmiston Island** (`85`) must be finished (After).
* Quest **Step 3: Participate in the shooting tournament at Suncrest Estate** (`87`) must be not finished (Before).

**NPC Text**

Ah, you must be the contestant Marcus spoke so highly of. Welcome to Suncrest Estate. You've arrived just in time for the tournament. We host this event every year for marksmen like yourself—those looking to prove their skills and earn some recognition. But I assure you, this competition is no easy feat.

**Player Input Options**

* I'm ready for the challenge. What can you tell me about the tournament? — opens **p1.2 - tournament goal** (`291`)

---

## p1.2 - tournament goal

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/291.json -->
**Dialogue ID:** `291`
**Source group:** `PERMIT - ML - Lord Ardocor`

**NPC Text**

Straight to the point, I see. Good. The tournament will consist of several rounds of target shooting, each testing different aspects of marksmanship—precision, speed, and accuracy over varying distances. Each target has a different score depending on difficulty. The more difficult, the more rewarding. Achieve a high score, and you'll gain more than just the respect of your peers.

**Player Input Options**

* And the rifle I'll be using? — opens **p1.3 - gun description** (`292`)

---

## p1.3 - gun description

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/292.json -->
**Dialogue ID:** `292`
**Source group:** `PERMIT - ML - Lord Ardocor`

**NPC Text**

Ah, yes. You'll be using an M14, a fine piece of craftsmanship. This semi-automatic rifle is known for its accuracy and reliability. It's perfectly suited for competitions like these. Treat it well, and it will serve you with unmatched precision.

**Player Input Options**

* I appreciate the opportunity, Lord Novskaya. I'll do my best. — opens **p1.4 - good luck!** (`293`)

---

## p1.4 - good luck!

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/293.json -->
**Dialogue ID:** `293`
**Source group:** `PERMIT - ML - Lord Ardocor`

**NPC Text**

Good. I expect nothing less. Remember, it's not just about your shooting skill—it's about focus and control. Keep your composure and make each shot count. When you're finished, return to me and we'll see how you fared. May your aim be steady and true.

**Player Input Options**

* Thank you. I'll give it my all.

---

## t1.1 - ammo supply

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/294.json -->
**Dialogue ID:** `294`
**Source group:** `PERMIT - ML - Lord Ardocor`

**Availability**

* Quest **Step 2: Talk to Lord Novskaya to receive your tournament instructions and gun** (`86`) must be finished (After).
* Quest **Step 4: Achieve a high score and returning gun** (`88`) must be not finished (Before).

**NPC Text**

Back so soon? Have you finished your round?

**Player Input Options**

* Actually, I've run out of ammo. Is there any way I can get some more? — opens **t1.2 - ammo supply** (`295`)

---

## t1.2 - ammo supply

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/295.json -->
**Dialogue ID:** `295`
**Source group:** `PERMIT - ML - Lord Ardocor`

**NPC Text**

Ah, I see. Shooting can deplete your resources quickly, especially under pressure. I can provide you with an extra box of ammunition. Just be sure to use it wisely—every shot counts in this tournament.

> Starts quest: **Ammo Refill** (`91`).

**Player Input Options**

* Thank you, Lord Novskaya. I appreciate your help.

---

## p2.1 - Closure and Congrats.

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/297.json -->
**Dialogue ID:** `297`
**Source group:** `PERMIT - ML - Lord Ardocor`

**Availability**

* Quest **Step 5: Talk to Lord Novskaya to conclude the tournament** (`89`) must be active.

**NPC Text**

Thank you for returning the firearm in such excellent condition! It's always a pleasure to lend my weapons to a skilled marksman like yourself. Now, let's discuss your performance in the tournament. I see you managed to secure 3rd place, just narrowly beating Eli Thompson by a single point.

Eli isn't known for his grace in defeat. I wouldn't be surprised if he sulks in a corner somewhere, nursing his bruised ego. He tends to take things a bit too personally, but it seems you've proven your worth on the field. Your marksmanship skills are truly commendable!

**Player Input Options**

* Thank you, Lord Novskaya! I appreciate the opportunity to compete. — opens **p2.2.1 - continue!** (`298`)
* I'm glad to have performed well, but I hope Eli doesn't take it too hard. — opens **p2.2.2 - Eli** (`299`)

---

## p2.2.1 - continue!

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/298.json -->
**Dialogue ID:** `298`
**Source group:** `PERMIT - ML - Lord Ardocor`

**NPC Text**

If you ever need another round of practice or guidance, my doors are always open. Now go forth, and continue to sharpen those skills. The world of marksmanship has much to offer, and I look forward to seeing you excel.

**Player Input Options**

* *No player options are configured.*

---

## p2.2.2 - Eli

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Lord Ardocor/299.json -->
**Dialogue ID:** `299`
**Source group:** `PERMIT - ML - Lord Ardocor`

**NPC Text**

Don't worry too much about Eli; he'll bounce back eventually. But this is just the beginning for you. With your talent, I can see you becoming a top contender in future tournaments. Keep practicing, and perhaps next time you'll take home the trophy!

**Player Input Options**

* *No player options are configured.*

---

## p1.1 First Arrival at Fort Harbenshire

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/305.json -->
**Dialogue ID:** `305`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**Availability**

* Quest **Step 1: Go to Fort Harbenshire** (`100`) must be finished (After).
* Quest **Step 3: Practice at the Shooting Range** (`102`) must be not finished (Before).

**NPC Text**

Ah, you must be the candidate Marcus Eldridge sent. Welcome to Fort Harbenshire.

**Player Input Options**

* That's right. I've come for the final test. — opens **p1.2** (`306`)

---

## p1.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/306.json -->
**Dialogue ID:** `306`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Good. You've made it this far, but the real challenge is just beginning. Fort Harbenshire isn't like any place you've trained before. This place was once the backbone of Rivetshore Island's defense, and today, it's going to put your skills to the ultimate test.

**Player Input Options**

* What can I expect? — opens **p1.3** (`307`)

---

## p1.3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/307.json -->
**Dialogue ID:** `307`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

We've set up a multi-phase exam. First, I want to see how you handle precision at our shooting range. After that, you'll move into a combat simulation inside the old ruined barracks. You'll be defending a target from waves of hostiles. Consider it your trial by fire.

**Player Input Options**

* Sounds intense. — opens **p1.4** (`308`)

---

## p1.4

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/308.json -->
**Dialogue ID:** `308`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

It is. But you didn't come all this way for an easy pass. You're here to prove you've got what it takes to handle high-pressure situations and defend a critical target.

Inside the keep, you'll find the range. Once you're ready, step in and take your shots. Afterward, come back to me, and I'll explain the next phase.

**Player Input Options**

* Got it. I'll head to the range. — opens **p1.5 First Arrival at Fort Harbenshire** (`309`)

---

## p1.5 First Arrival at Fort Harbenshire

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/309.json -->
**Dialogue ID:** `309`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Before you go, take this Dragunov rifle.

It's a good piece—capable of long-range accuracy. Make sure you give it your best shot. We need to see what you're made of before we move on to the next step of your exam.

Once you're done at the range, I'll brief you on the next part of your exam. Remember, focus on your shooting, and don't get distracted. I expect you to perform well. Now go on, and make sure you hit the targets!

**Player Input Options**

* *No player options are configured.*

---

## t1.1 ammo supply

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/310.json -->
**Dialogue ID:** `310`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**Availability**

* Quest **Step 3: Practice at the Shooting Range** (`102`) must be active.

**NPC Text**

Finished already?

**Player Input Options**

* Not quite. I'm running low on ammo, though. — opens **t1.2** (`311`)

---

## t1.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/311.json -->
**Dialogue ID:** `311`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Running low? You haven't even finished the first phase, and you're asking for more ammo?

**Player Input Options**

* Just need a bit more to wrap up the practice. — opens **t1.3** (`312`)

---

## t1.3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/312.json -->
**Dialogue ID:** `312`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Hmph. Should've been more careful with your shots. But fine, I'll get you a resupply.

> Starts quest: **Ammo Resupply** (`110`).

**Player Input Options**

* *No player options are configured.*

---

## p2.1 Instructions for Final Exam

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/313.json -->
**Dialogue ID:** `313`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**Availability**

* Quest **Step 3: Practice at the Shooting Range** (`102`) must be finished (After).
* Quest **Step 5: Find the ruined barracks and locate Guardian-RX** (`104`) must be not finished (Before).

**NPC Text**

Alright, now that you've had some practice at the range, it's time for the next step of your exam. Head over to the ruined barracks on the southwest side of the fort. You'll find a robot named Guardian-RX waiting for you there. He's programmed for defense simulations, and your job is to protect him from incoming threats.

**Player Input Options**

* How do I start the simulation? — opens **p2.2** (`314`)

---

## p2.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/314.json -->
**Dialogue ID:** `314`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Simple. Just interact with Guardian-RX once you get there, and the simulation will kick off. Make sure you're prepared, because once it starts, you'll be facing waves of enemy robots trying to take him down.

**Player Input Options**

* What kind of weapons do I have for this? — opens **p2.3 Instructions for Final Exam** (`315`)

---

## p2.3 Instructions for Final Exam

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/315.json -->
**Dialogue ID:** `315`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Glad you asked. In addition to the Dragunov you used at the range, here's the AA-12 shotgun. It's fully automatic and should come in handy when things get chaotic. Use it wisely, and remember to scavenge for ammo around the ruins if you run low.

**Player Input Options**

* Thanks, Captain. I'll head over to Guardian-RX now.

---

## p3.1 Debrief with Captain Adrian Falkner

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/316.json -->
**Dialogue ID:** `316`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**Availability**

* Quest **Step 8: Return the weapons to Captain Adrian Falkner** (`107`) must be finished (After).
* Quest **Step 10: Collect the final score at any post office** (`109`) must be not finished (Before).

**NPC Text**

Good to see you again, and thanks for returning the guns. Always good to keep the armory well-stocked.

So... how do you think it went out there? I won't lie, that was no walk in the park, but you made it through. Guardian-RX is still standing, so that's already something to be proud of.

**Player Input Options**

* It was intense, but I managed. I'm just hoping it was enough. — opens **p3.2** (`317`)

---

## p3.2

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/317.json -->
**Dialogue ID:** `317`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

That'll be for the results to say. Speaking of which, I'm not authorized to reveal your score just yet. Bureaucracy, you know how it goes. You'll need to swing by any post office to get your final assessment. They should have it ready for you shortly.

**Player Input Options**

* Got it. Anything else? — opens **p3.3** (`318`)

---

## p3.3

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/318.json -->
**Dialogue ID:** `318`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

Yeah, about the stuff you picked up—ammo, medkits, energy drinks... you can keep all of that. Consider it a parting gift from the fort. You'll need it more than we do, I reckon.

**Player Input Options**

* Thanks. I'll make good use of it. — opens **p3.4 Debrief with Captain Adrian Falkner** (`319`)

---

## p3.4 Debrief with Captain Adrian Falkner

<!-- Source: world/customnpcs/dialogs/PERMIT - ML - Captain Adrian Falkner/319.json -->
**Dialogue ID:** `319`
**Source group:** `PERMIT - ML - Captain Adrian Falkner`

**NPC Text**

No problem. You've earned it. Well, that wraps it up for you here at Fort Harbenshire. You've got what you need. Best of luck with your results. Now get to that post office, and good luck with Eldridge once you have your score.

**Player Input Options**

* Thanks again, Captain. I'll be on my way.

---

## ML lock

<!-- Source: world/customnpcs/dialogs/PERMITS - Gun Shop locks/332.json -->
**Dialogue ID:** `332`
**Source group:** `PERMITS - Gun Shop locks`

**Availability**

* Quest **Your Marksman License** (`112`) must be not finished (Before).

**NPC Text**

To purchase those items, you must have the Marksman License.

**Player Input Options**

* *No player options are configured.*

---

## Force ML Unlock

<!-- Source: world/customnpcs/dialogs/PERMITS - Gun Shop locks/333.json -->
**Dialogue ID:** `333`
**Source group:** `PERMITS - Gun Shop locks`

**NPC Text**

Marksman Lisence now granted.

> Starts quest: **Your Marksman License** (`112`).

**Player Input Options**

* *No player options are configured.*

---

## Related dialogue maintained elsewhere

These pages reference this questline but belong to another questline's source dialogue folder:

* **p1.1 - Start** (`41`) → [Harlow Weaponry Solutions](../Harlow%20Weaponry%20Solutions/Dialogue.md)
* **p0 - Unavailable ML** (`447`) → [Harlow Weaponry Solutions](../Harlow%20Weaponry%20Solutions/Dialogue.md)
