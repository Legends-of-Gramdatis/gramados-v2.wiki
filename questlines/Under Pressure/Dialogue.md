# Dialogue - Under Pressure

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## Post-Inspection Briefing

<!-- Source: world/customnpcs/dialogs/Under Pressure/490.json -->
**Dialogue ID:** `490`
**Source group:** `Under Pressure`

**Availability**

* Quest **Whispers in the Pipes** (`132`) must be finished (After).
* Quest **Final Confirmation** (`150`) must be not finished (Before).

**NPC Text**

Soot? Steam leaks? Dammit. I was hoping it was just a fuse.

Well, you’ve got good eyes. That thing’s been clunking along since my grandfather’s time. Believe it or not - Seagull Trin himself came through here. Refit the boiler using leftover kiln piping... and a strange regulator no one's made since.

If that part’s busted, we’ve got a problem. But if anyone still has records… it’ll be the Trin dealership by the old Atelier de la Roche Brune. They handle all the historic requests.

**Player Input Options**

* I'll head there now.

---

## Greeting

<!-- Source: world/customnpcs/dialogs/Under Pressure/491.json -->
**Dialogue ID:** `491`
**Source group:** `Under Pressure`

**NPC Text**

Welcome to Trin of Trignat-en-Traume! What can I help you with today?

**Player Input Options**

* I’m here about an old boiler. Bakery in town - Moulin-Fournelet. - opens **Boiler Enquiry** (`492`)

---

## Boiler Enquiry

<!-- Source: world/customnpcs/dialogs/Under Pressure/492.json -->
**Dialogue ID:** `492`
**Source group:** `Under Pressure`

**Availability**

* Quest **Route to Records** (`134`) must be finished (After).
* Quest **To the Depot** (`138`) must be not finished (Before).

**NPC Text**

That bakery boiler? You’re serious? I’ve heard the story, yeah - something about Seagull Trin patching it up during a supply shortage. Honestly didn’t think it was still running.

We don’t keep those kinds of parts in the front office. But if you’re looking for help, the folks in the repair bay know the older designs better than I do. Head through the big opening in the north wall - it leads straight into the garage.

**Player Input Options**

* On my way. - dialogue

---

## TMR1.1 Greeting

<!-- Source: world/customnpcs/dialogs/Under Pressure/493.json -->
**Dialogue ID:** `493`
**Source group:** `Under Pressure`

**Availability**

* Quest **Speak to the Clerk** (`135`) must be finished (After).
* Quest **Old Hands, Faded Blueprints** (`142`) must be not finished (Before).

**NPC Text**

You’re the one Julien sent? Alright, come on in. I was told you’ve got an old boiler acting up. What’s the story?

**Player Input Options**

* It’s a mess. Soot everywhere, steam leaks. Weird old fittings too. - opens **TMR Description Received** (`494`)

---

## TMR Description Received

<!-- Source: world/customnpcs/dialogs/Under Pressure/494.json -->
**Dialogue ID:** `494`
**Source group:** `Under Pressure`

**NPC Text**

Hmm. You’re describing something that sounds a lot like a custom rig. Let me guess - ceramic housing? Over-threaded pipe ends? You’re probably dealing with one of the Seagull-era retrofits.

Julien called ahead, said you handled that rat infestation too. That got you some points in our book. Not everyone respects grain stock and gear equally.

**Player Input Options**

* Any chance you’ve got a replacement part for it? - opens **TMR Warehouse Access** (`495`)

---

## TMR Warehouse Access

<!-- Source: world/customnpcs/dialogs/Under Pressure/495.json -->
**Dialogue ID:** `495`
**Source group:** `Under Pressure`

**NPC Text**

Wish I could say we had one in stock - but no. That part’s a relic. We haven’t used those since before most of our team was even born.

You’ve got one last hope: the old Trin assembly depot, Atelier de la Grange. It’s from the 640s GE (1940s), built back when the family still assembled vehicles right here in Trignat-en-Traume. After the production line shut down in the 690s GE (1990s), it became a sort of catch-all - spare parts, damaged units, prototype leftovers. Nobody’s sorted it in years.

**Player Input Options**

* Where is this Atelier de la Grange? - opens **TMR Atelier de la Grange** (`542`)

---

## TMR2.1 Blueprint Returned

<!-- Source: world/customnpcs/dialogs/Under Pressure/496.json -->
**Dialogue ID:** `496`
**Source group:** `Under Pressure`

**Availability**

* Quest **Scrapyard of History** (`139`) must be finished (After).
* Quest **The Fuel Station Job Pt.1** (`143`) must be not finished (Before).

**NPC Text**

Well now… look what you’ve dug up. This is one of the early schematics for the thermal regulator. Handmade, looks like. Paper’s older than my dad’s wrench set.

They didn’t just toss these around. Whoever drew this was either working on something unique or desperate.

**Player Input Options**

* So... what does it mean for the boiler? - opens **TMR2.2 Technical Insight** (`497`)

---

## TMR2.2 Technical Insight

<!-- Source: world/customnpcs/dialogs/Under Pressure/497.json -->
**Dialogue ID:** `497`
**Source group:** `Under Pressure`

**NPC Text**

It confirms it, alright. The part you’re missing is a pressure-tolerant thermal regulator, ceramic casing, wide thread. But not just any unit - this one had custom heat channels, probably hand-milled. Prototype-grade.

And those weren’t mass-produced. Hell, this design was used in exactly one application we know of - experimental steam-assist systems in low-output builds. Trin tried them in the late 640s and early 650s GE (late 1940s and early 1950s)… scrapped the project not long after.

We don’t build or stock these anymore. Haven’t for decades.

**Player Input Options**

* So... we're stuck? - opens **TMR2.3 The Lead** (`498`)

---

## TMR2.3 The Lead

<!-- Source: world/customnpcs/dialogs/Under Pressure/498.json -->
**Dialogue ID:** `498`
**Source group:** `Under Pressure`

**NPC Text**

Maybe. But there’s one guy who might know more than all of us put together.

Name’s Almard Feros. Used to work Trin’s original line here in Trignat-en-Traume before they moved the major ops to Rivetshore. He helped assemble the first batch of Trumons, Footpathers, the works. Eventually transferred to the Rivetshore plant when it opened in 666 GE (1966).

He’d know if that part ever made it into production - or if it was just one of Seagull’s mad experiments.

**Player Input Options**

* Where can I find him? - opens **TMR2.4 Where to Look** (`499`)

---

## TMR2.4 Where to Look

<!-- Source: world/customnpcs/dialogs/Under Pressure/499.json -->
**Dialogue ID:** `499`
**Source group:** `Under Pressure`

**NPC Text**

Buglaton, east side. Brick rowhouse in a sea of painted ones. Looks like a sore thumb, but that’s Almard - no time for flashy coats or new trims.

He’s long retired, but folks say his garage is still cleaner than most clinics. If anyone remembers this part or even has a lead on a working one… it’s him.

Just... don’t try to impress him with buzzwords. He’s old-school. Bring the blueprint, and keep it respectful.

**Player Input Options**

* Thanks. I’ll head there now.

---

## AF1.1 Grumpy Welcome

<!-- Source: world/customnpcs/dialogs/Under Pressure/500.json -->
**Dialogue ID:** `500`
**Source group:** `Under Pressure`

**Availability**

* Quest **Brick Among Clay** (`141`) must be finished (After).
* Quest **The Fuel Station Job Pt.1** (`143`) must be not finished (Before).

**NPC Text**

-BANG BANG- …You knock like the police. What now?

...If it’s about that damn chimney inspection again, I told them: I burn clean coal!

*The door creaks open slowly.*

Oh, you're not one of those clipboard vultures. You're too confused looking.

**Player Input Options**

* I’m actually looking for someone who worked on Trin engines. Specifically... thermal regulators? - opens **AF1.2 Confused Old Man** (`501`)

---

## AF1.2 Confused Old Man

<!-- Source: world/customnpcs/dialogs/Under Pressure/501.json -->
**Dialogue ID:** `501`
**Source group:** `Under Pressure`

**NPC Text**

Thermal what-now? Regulator? You from the parts commission?

*He squints hard.*

You don’t look like you know a carburetor from a croissant. What’s this about, really?

**Player Input Options**

* It's for a bakery, actually. In Trignat-en-Traume. The boiler's broken. It's an old one - Seagull Trine himself apparently helped install it. - opens **AF1.3 Wait, What?** (`502`)

---

## AF1.3 Wait, What?

<!-- Source: world/customnpcs/dialogs/Under Pressure/502.json -->
**Dialogue ID:** `502`
**Source group:** `Under Pressure`

**NPC Text**

...A bakery boiler? …In Trignat-en-Traume? Seagull Trine?

*He snorts.*

You been drinking engine coolant or something?

Seagull Trin didn’t do plumbing, kid. He helped design engines, suspension systems, even a few military contracts. But a bakery…?

*He pauses. Thinks.*

...Wait. Hold on.

**Player Input Options**

* Look, I found this blueprint in the Trin warehouse. Matches what broke. - opens **AF1.4 Realization** (`503`)

---

## AF1.4 Realization

<!-- Source: world/customnpcs/dialogs/Under Pressure/503.json -->
**Dialogue ID:** `503`
**Source group:** `Under Pressure`

**NPC Text**

*He takes the blueprint with trembling fingers.*

...Well I’ll be greased and grounded. This... this is a TR-42 Thermo-Reg. Look here - ceramic shell, triple-thread coupling, hexagonal core channel. That’s the real deal.

*He points to a small faded stamp.*

That’s my seal. Stamped this myself back in… '46? Maybe '47?

There were only about 30 of these ever built. Prototypes, too tricky for mass production. Only Seagull ever asked for spares.

**Player Input Options**

* So this is the part the boiler needs? - opens **AF1.5 Ramble & Warning** (`504`)

---

## AF1.5 Ramble & Warning

<!-- Source: world/customnpcs/dialogs/Under Pressure/504.json -->
**Dialogue ID:** `504`
**Source group:** `Under Pressure`

**NPC Text**

Not just any part, @p - this is a rare bird. A headache and a masterpiece. Built to handle inconsistent pressure flow with minimal lag. Overkill for a bakery? Sure. But Seagull had a soft spot for ridiculous fixes.

*He sets the blueprint down gently.*

But you’re outta luck. If your unit blew, it’s firewood now. You won’t find another one in the mail.

Unless…

*He leans in a bit.*

There’s an old Trin fuel station and depot, called Depot Kirelli, just north of the steel mill. Northeast of the Rivetshore Cité-Trin - you probably passed it coming in from the rowhouses.

Back in the day, they stocked all kinds of parts for roadside repairs. Later, it doubled as a dump for surplus and rejected gear. Including experimental stuff like this.

**Player Input Options**

* So it might still be there? - opens **AF1.6 The Catch** (`505`)

---

## AF1.6 The Catch

<!-- Source: world/customnpcs/dialogs/Under Pressure/505.json -->
**Dialogue ID:** `505`
**Source group:** `Under Pressure`

**NPC Text**

Could be, yeah. But don’t expect a welcome mat. Last I heard, some scavvers moved in. Got in through the service alley. Not sure what they’re after - vintage pumps maybe, or the black-market scrap trade.

They’ve been holed up there a while. Folks keep their distance.

*He taps the blueprint one last time.*

If there’s a working TR-42 regulator still ticking on this planet… it’s probably rotting under a tarp in that depot.

*He gives a dry chuckle.*

Course, it’ll only cost you a few bruises and maybe a tetanus booster.

**Player Input Options**

* Sounds like a party. I’ll check it out.

---

## AF2.1 Welcome Back

<!-- Source: world/customnpcs/dialogs/Under Pressure/529.json -->
**Dialogue ID:** `529`
**Source group:** `Under Pressure`

**Availability**

* Quest **Back to the Source** (`146`) must be finished (After).
* Quest **Under Pressure** (`154`) must be not finished (Before).

**NPC Text**

Well well… you actually pulled it off. Don’t tell me you went to Depot Kirelli.

**Player Input Options**

* I did. Got the part right here. - opens **AF2.2 Grudging Admiration** (`530`)

---

## AF2.2 Grudging Admiration

<!-- Source: world/customnpcs/dialogs/Under Pressure/530.json -->
**Dialogue ID:** `530`
**Source group:** `Under Pressure`

**NPC Text**

Ten years ago, I’d have told you to leave that place sealed shut. But I’ll be damned… it’s real.

**Player Input Options**

* Will it work? - opens **AF2.3 Final Advice** (`531`)

---

## AF2.3 Final Advice

<!-- Source: world/customnpcs/dialogs/Under Pressure/531.json -->
**Dialogue ID:** `531`
**Source group:** `Under Pressure`

**NPC Text**

If you calibrate the threading right - not too tight, not too eager - that part will hum like a dream.

It was meant for fire. Not brute force. Don’t treat it like a socket wrench.

**Player Input Options**

* Thanks, Almard.

---

## TMR3.1 Surprise Return

<!-- Source: world/customnpcs/dialogs/Under Pressure/532.json -->
**Dialogue ID:** `532`
**Source group:** `Under Pressure`

**Availability**

* Quest **Back to Trignat-en-Traume** (`148`) must be finished (After).
* Quest **Under Pressure** (`154`) must be not finished (Before).

**NPC Text**

Hey! That’s… the actual regulator? You’re serious?

**Player Input Options**

* Found it at Depot Kirelli. Alongside a few hostiles. - opens **TMR3.2 Quick Scan** (`533`)

---

## TMR3.2 Quick Scan

<!-- Source: world/customnpcs/dialogs/Under Pressure/533.json -->
**Dialogue ID:** `533`
**Source group:** `Under Pressure`

**NPC Text**

Still intact. Ceramic shell's not cracked, pins look factory-tight.

Honestly? Might be the best-preserved TR-42 I’ve seen. Ever.

**Player Input Options**

* So it's good to install? - opens **TMR3.3 Clearance Given** (`534`)

---

## TMR3.3 Clearance Given

<!-- Source: world/customnpcs/dialogs/Under Pressure/534.json -->
**Dialogue ID:** `534`
**Source group:** `Under Pressure`

**NPC Text**

If it passed your scavenger gauntlet and this visual check… yeah.

Just don’t skip the boiler recalibration. You’ll want to test your memory first.

**Player Input Options**

* Got it.

---

## Expectant Look

<!-- Source: world/customnpcs/dialogs/Under Pressure/535.json -->
**Dialogue ID:** `535`
**Source group:** `Under Pressure`

**Availability**

* Quest **Final Confirmation** (`150`) must be finished (After).
* Quest **Know What You Fix** (`152`) must be not finished (Before).

**NPC Text**

Please tell me that’s the part. You look like you’ve been through five layers of rust and crime.

**Player Input Options**

* It is. Had to wrestle it out of a depot full of mafia thugs. - opens **Processing** (`536`)

---

## Processing

<!-- Source: world/customnpcs/dialogs/Under Pressure/536.json -->
**Dialogue ID:** `536`
**Source group:** `Under Pressure`

**NPC Text**

...You’re joking. No?

You’re telling me my oven was one component away from sparking a criminal turf war?

**Player Input Options**

* Apparently it’s rare tech. - opens **Hope Returns** (`537`)

---

## Hope Returns

<!-- Source: world/customnpcs/dialogs/Under Pressure/537.json -->
**Dialogue ID:** `537`
**Source group:** `Under Pressure`

**NPC Text**

Well... if you think it'll work... then let's do it.

The dough's been waiting long enough.

**Player Input Options**

* Boiler room, here I come.

---

## Warmth Returns

<!-- Source: world/customnpcs/dialogs/Under Pressure/538.json -->
**Dialogue ID:** `538`
**Source group:** `Under Pressure`

**Availability**

* Quest **Heat Returns** (`153`) must be finished (After).
* Dialogue **Curtain Call** (`541`) must be not yet seen (Before).

**NPC Text**

It's... warm.

*Julien stands still for a second, as if afraid the feeling might vanish. Then he runs a hand along the side of the oven, eyes gleaming.*

By the holy seagull, it's actually warm!

**Player Input Options**

* All thanks to a prototype regulator and a bit of crime-fighting. - opens **A Smile and a Slap** (`539`)

---

## A Smile and a Slap

<!-- Source: world/customnpcs/dialogs/Under Pressure/539.json -->
**Dialogue ID:** `539`
**Source group:** `Under Pressure`

**NPC Text**

Honestly? I thought you were nuts when you said you'd go find the part.

I expected duct tape. Maybe a prayer. Not this.

*He chuckles, a little hoarse.*

If Seagull Trin were still around, I think he'd owe you a loaf. Or a factory.

**Player Input Options**

* Just happy the oven's back. - opens **New Batch Rising** (`540`)

---

## New Batch Rising

<!-- Source: world/customnpcs/dialogs/Under Pressure/540.json -->
**Dialogue ID:** `540`
**Source group:** `Under Pressure`

**NPC Text**

There's sourdough proofing already. First batch's yours - no charge.

Unless you want it illegal vintage style. I'm still not sure how to price that.

*He pauses, expression softening as he looks toward the bakery windows.*

This place... it lives again. Thanks to you.

**Player Input Options**

* Happy to help, Julien. - opens **Curtain Call** (`541`)

---

## Curtain Call

<!-- Source: world/customnpcs/dialogs/Under Pressure/541.json -->
**Dialogue ID:** `541`
**Source group:** `Under Pressure`

**NPC Text**

One more thing, though.

*He leans in slightly, voice dropping with just a flicker of mystery.*

If anyone asks where you got that part... you didn't.

And if you ever find another one like it-

*He taps the counter twice.*

Bring it here. Quietly.

**Player Input Options**

* *No player options are configured.*

---

## TMR Atelier de la Grange

<!-- Source: world/customnpcs/dialogs/Under Pressure/542.json -->
**Dialogue ID:** `542`
**Source group:** `Under Pressure`

**NPC Text**

You’ll find it just southwest of here, between the pond and the Trin family house. Stone building, matching the rest of the town. Looks quiet on the outside, but inside it’s a scrapyard of history. If that regulator - or even a schematic - survived, it’ll be somewhere in there.

Keep your eyes open, and… maybe wear a helmet. Some of those old crates aren’t what I’d call stable.

**Player Input Options**

* Got it. Heading there now.

---

## Question 1 - Island of Origin

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/506.json -->
**Dialogue ID:** `506`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

On which island was the Trin brand founded?

**Player Input Options**

* Gramados Island - opens **Retry Message** (`507`)
* Foréval Island - opens **Question 2 - Name Meaning** (`509`)
* Solterra Island - opens **Retry Message** (`507`)
* Rivetshore Island - opens **Retry Message** (`507`)
* Monsalac Island - opens **Retry Message** (`507`)
* Greyvale Island - opens **Retry Message** (`507`)

---

## Retry Message

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/507.json -->
**Dialogue ID:** `507`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Hides the NPC while this page is displayed.

**NPC Text**

That’s not it. Think back - or maybe pay more attention next time.

You’ll need to start the quiz over from question one.

**Player Input Options**

* Alright, let’s try again. - opens **Question 1 - Island of Origin** (`506`)

---

## Quiz Start

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/508.json -->
**Dialogue ID:** `508`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Hides the NPC while this page is displayed.

**Availability**

* Quest **News from the Pipes** (`151`) must be finished (After).

**NPC Text**

Alright, @p. You’ve got the part. But plugging it into that boiler without understanding what it is?

That’s like tossing spices into soup without checking if it’s soup or solvent.

Let’s test your knowledge first. You pass, we install. You fail, we reset. Fair?

**Player Input Options**

* I’m ready. Let’s do this. - opens **Question 1 - Island of Origin** (`506`)

---

## Question 2 - Name Meaning

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/509.json -->
**Dialogue ID:** `509`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What does 'Trin' originally refer to?

**Player Input Options**

* A local bird species - opens **Retry Message** (`507`)
* A founder's surname - opens **Question 3 - Founding Years** (`510`)
* A mechanical part - opens **Retry Message** (`507`)
* A steam engine prototype - opens **Retry Message** (`507`)

---

## Question 3 - Founding Years

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/510.json -->
**Dialogue ID:** `510`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What decade was Trin founded?

**Player Input Options**

* 630s GE (1930s) - opens **Question 4 - Seagull’s Signature** (`511`)
* 670s GE (1970s) - opens **Retry Message** (`507`)
* 650s GE (1950s) - opens **Retry Message** (`507`)
* 610s GE (1910s) - opens **Retry Message** (`507`)

---

## Question 4 - Seagull’s Signature

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/511.json -->
**Dialogue ID:** `511`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Seagull Trin was known for...?

**Player Input Options**

* Inventing diesel - opens **Retry Message** (`507`)
* Rigging improvised solutions during material shortages - opens **Question 5 - Boiler Functionality** (`512`)
* Refusing all modern technologies - opens **Retry Message** (`507`)
* Designing only luxury vehicles - opens **Retry Message** (`507`)

---

## Question 5 - Boiler Functionality

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/512.json -->
**Dialogue ID:** `512`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What’s the main role of a thermal regulator in a boiler?

**Player Input Options**

* Controlling temperature and pressure safely - opens **Question 6 - First Trin Vehicle** (`513`)
* Measuring external humidity - opens **Retry Message** (`507`)
* Distributing water evenly - opens **Retry Message** (`507`)
* Adding steam pressure - opens **Retry Message** (`507`)

---

## Question 6 - First Trin Vehicle

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/513.json -->
**Dialogue ID:** `513`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What was the first vehicle built by Trin Motors?

**Player Input Options**

* Trin Rodeo - opens **Retry Message** (`507`)
* Trin Trumon - opens **Question 7 - Assembly Origins** (`514`)
* Trin Keipan - opens **Retry Message** (`507`)
* Trin Footpather - opens **Retry Message** (`507`)
* Trin Old Limo - opens **Old Limo? I See You.** (`528`)

---

## Question 7 - Assembly Origins

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/514.json -->
**Dialogue ID:** `514`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What was the name of the first Trin assembly facility?

**Player Input Options**

* Facility 07 - The Twingo Plant - opens **Retry Message** (`507`)
* Atelier de la Grange - opens **Retry Message** (`507`)
* Rivetshore Cité-Trin - opens **Retry Message** (`507`)
* Ateliers de la Roche Brune - opens **Question 8 - Ceramics to Chassis** (`515`)

---

## Question 8 - Ceramics to Chassis

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/515.json -->
**Dialogue ID:** `515`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What was the Ateliers de la Roche Brune near the Trin family house originally used as?

**Player Input Options**

* A ceramics workshop - opens **Question 9 - Refueling Legacy** (`516`)
* A feldspar mine - opens **Retry Message** (`507`)
* A vehicle assembly plant - opens **Retry Message** (`507`)
* A textile mill - opens **Retry Message** (`507`)

---

## Question 9 - Refueling Legacy

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/516.json -->
**Dialogue ID:** `516`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What is the name of the old Trin fuel depot and station northeast of Rivetshore Cité-Trin?

**Player Input Options**

* Depot Kirelli - opens **Question 10 - Buglaton Boom** (`517`)
* Pump 4-A - opens **Retry Message** (`507`)
* Central Fillpoint - opens **Retry Message** (`507`)
* TrinRefuel East - opens **Retry Message** (`507`)

---

## Question 10 - Buglaton Boom

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/517.json -->
**Dialogue ID:** `517`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

When did Trin Motors open its factory in Rivetshore (Rivetshore Cité-Trin)?

**Player Input Options**

* 642 GE (1942) - opens **Retry Message** (`507`)
* 671 GE (1971) - opens **Retry Message** (`507`)
* 656 GE (1956) - opens **Retry Message** (`507`)
* 666 GE (1966) - opens **Question 11 - Boiler Core** (`518`)

---

## Question 11 - Boiler Core

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/518.json -->
**Dialogue ID:** `518`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What material is the prototype thermal regulator encased in?

**Player Input Options**

* Ceramic - opens **Question 12 - Inner Workings** (`519`)
* Aluminum - opens **Retry Message** (`507`)
* Cast iron - opens **Retry Message** (`507`)
* Stainless steel - opens **Retry Message** (`507`)

---

## Question 12 - Inner Workings

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/519.json -->
**Dialogue ID:** `519`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What unusual engineering detail appears on the regulator blueprint?

**Player Input Options**

* Spiral coolant coils - opens **Retry Message** (`507`)
* A hexagonal core channel - opens **Question 13 - Cancelled Potential** (`520`)
* Fold-out heat wings - opens **Retry Message** (`507`)
* Triple ignition wires - opens **Retry Message** (`507`)

---

## Question 13 - Cancelled Potential

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/520.json -->
**Dialogue ID:** `520`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Why wasn’t the TR-42 regulator mass-produced?

**Player Input Options**

* Too tricky for mass production - opens **Question 14 - Last Remaining** (`521`)
* Patent conflict - opens **Retry Message** (`507`)
* Contained radioactive materials - opens **Quiz Start** (`508`)
* Failed safety tests - opens **Retry Message** (`507`)

---

## Question 14 - Last Remaining

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/521.json -->
**Dialogue ID:** `521`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Where was the working unit of the TR-42 thermal regulator discovered?

**Player Input Options**

* Atelier de la Grange - opens **Retry Message** (`507`)
* Trignat-en-Traume Trin Dealership - opens **Retry Message** (`507`)
* Depot Kirelli - opens **Question 15 - The Kirelli Holdouts** (`522`)
* Buglaton Junkyard - opens **Retry Message** (`507`)

---

## Question 15 - The Kirelli Holdouts

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/522.json -->
**Dialogue ID:** `522`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What kind of group had occupied Depot Kirelli?

**Player Input Options**

* Mafia scavengers - opens **Question 16 - Prototype Numbers** (`523`)
* Government inspectors - opens **Retry Message** (`507`)
* Corrupt engineers - opens **Retry Message** (`507`)
* Local teenagers - opens **Retry Message** (`507`)

---

## Question 16 - Prototype Numbers

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/523.json -->
**Dialogue ID:** `523`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

How many TR-42 regulators were originally produced?

**Player Input Options**

* Around 30 - opens **Question 17 - Special Request** (`524`)
* About 10 - opens **Retry Message** (`507`)
* Over 200 - opens **Retry Message** (`507`)
* Just 3 - opens **Retry Message** (`507`)

---

## Question 17 - Special Request

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/524.json -->
**Dialogue ID:** `524`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Who’s the only known person to request multiple spare regulators during production?

**Player Input Options**

* Julien Fournelet’s grandfather - opens **Retry Message** (`507`)
* The Ministry of Transport - opens **Retry Message** (`507`)
* Almard Feros - opens **Retry Message** (`507`)
* Seagull Trin - opens **Question 18 - Signed by History** (`525`)

---

## Question 18 - Signed by History

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/525.json -->
**Dialogue ID:** `525`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

Who stamped the blueprint you recovered?

**Player Input Options**

* Almard Feros - opens **Question 19 - Final Step** (`526`)
* Seagull Trin - opens **Retry Message** (`507`)
* Peter Trin - opens **Retry Message** (`507`)
* Bruno Dace - opens **Retry Message** (`507`)

---

## Question 19 - Final Step

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/526.json -->
**Dialogue ID:** `526`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Uses the dialogue-choice wheel.
* Hides the NPC while this page is displayed.

**NPC Text**

What must be done before installing the part?

**Player Input Options**

* Calibrate the threading and orientation - opens **Diagnostic Complete** (`527`)
* Oil the boiler’s flywheel - opens **Retry Message** (`507`)
* Scrub the soot build-up - opens **Retry Message** (`507`)
* Reset the bakery fuseboard - opens **Retry Message** (`507`)

---

## Diagnostic Complete

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/527.json -->
**Dialogue ID:** `527`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Hides the NPC while this page is displayed.

**NPC Text**

That’s it. All answers correct.

You’ve done your homework - and more.

Threading calibrated… seal engaged… regulator seated.

Let’s bring the old beast back to life.

**Player Input Options**

* Fire it up.

---

## Old Limo? I See You.

<!-- Source: world/customnpcs/dialogs/Under Pressure Quizz/528.json -->
**Dialogue ID:** `528`
**Source group:** `Under Pressure Quizz`

**Page Behavior**

* Hides the NPC while this page is displayed.
* Escape-to-close is disabled.

**NPC Text**

You picked the Trin Old Limo?

Heh... That one never rolled off the line - not officially.

*A quiet rumble echoes behind the walls. It's almost like the boiler just chuckled.*

Respect for remembering the prototype that started it all.

But in this quiz, history still calls for the Trumon.

**Player Input Options**

* Right, let's try again. - opens **Question 6 - First Trin Vehicle** (`513`)

---

## Related dialogue maintained elsewhere

These pages reference this questline but belong to another questline's source dialogue folder:

* **Back in Action** (`479`) → [Of Mice and Flour](../Of%20Mice%20and%20Flour/Dialogue.md)
* **Boiler Trouble Start** (`485`) → [Of Mice and Flour](../Of%20Mice%20and%20Flour/Dialogue.md)
