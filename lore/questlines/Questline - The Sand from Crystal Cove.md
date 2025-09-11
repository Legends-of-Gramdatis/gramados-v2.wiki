# The Sand from Crystal Cove

## NPC: Maëline Courbe

*Location: Atelier de la Verrière (Rivermarch, Feldpard)*
*Glass artisan, known for her work with ultra-clear glass sourced from Crystal Cove*

---

## **Initial Dialogue - "Trade or Talk?"**

### **Page Title**: *Glass or Gossip?*

**Text**:
Ah, welcome! Here for fine glassware or idle talk?
*Her eyes twinkle.*
Both are free, but one costs more time.

**Player Input**:

* "I'd like to buy glassware." → *\[Opens Trade GUI]*
* "I'm curious about this place." → *\[Goes to: "Glass Roots"]*

---

## **Lore Presentation Dialogue - "Glass Roots"**

### **Page Title**: *Glass Roots*

**Text**:
You're standing in what used to be a barn, believe it or not. We shaped it into this workshop bit by bit.
*She gestures around with a faint smile.*
Every pane, every shelf - handmade. And hot as a furnace in summer.

**Player Input**:

* "Why here, of all places?" → *\[Goes to: "Rivermarch's Edge"]*

---

### **Page Title**: *Rivermarch's Edge*

**Text**:
This ridge is the very border of Rivermarch and Alden Peaks. Carral lands end where the tree line fades.
*She taps the window.*
Everything here must be hauled in. That's why I make my own.

**Player Input**:

* "And the glass itself?" → *\[Goes to: "A Secret Sand"]*

---

### **Page Title**: *A Secret Sand*

**Text**:
Not all sand is equal. I use what I can find nearby, but the purest comes from a far-off place...
*She hesitates, then lowers her voice.*
Crystal Cove.

**Player Input**:

* "That name sounds magical." → *\[Goes to: "One Long Day"]*

---

### **Page Title**: *One Long Day*

**Text**:
Sometimes I make the trip - but it's far. You'd have to cross half the island, past Krelmor's ridge, all the way to the southwestern coast.
*She exhales.*
It takes the car and most of the day. That's time I can't spend shaping glass or being with my family.

**Player Input**:

* "Would it help if I fetched some for you?" → *\[Goes to: "No Sand Wasted"]*
* "Thanks for the story." → *\[End Dialogue]*

---

### **Page Title**: *No Sand Wasted*

**Text**:
*Her eyes brighten.*
You'd really go? I need only a small amount - from the little dune in the lagoon itself.
*She leans closer.*
It glimmers in the light. You'll know it when you see it.

**\[Quest Start: "The Clear Gift"]**

---

## **Repeat Dialogue (After Quest Completion)**

### **Page Title**: *Back Again?*

**Text**:
Ah, the dune-runner returns! Here to browse, chat, or take another scenic drive across Feldpard?

**Player Input**:

* "I'd like to buy more glassware." → *\[Opens Trade GUI]*
* "Remind me of the story of this place." → *\[Goes to: "Glass Roots"]*
* "Need another batch of sand?" → *\[Goes to: "No Sand Wasted"]*

---

## QUESTLINE: **The Clear Gift**

### QUEST 1: **Across the Island**

**Quest Log (Objective Text)**:
Maëline told me about a unique dune at the center of Crystal Cove - the finest glass sand comes from there. I need to travel all the way across Feldpard to the southwest and stand on the dune to collect it.

**Objective**:

* Travel to **Crystal Cove**
  *(Location trigger: player reaches the central dune in the lagoon)*

**On Completion**:
The wind is still. The sand here glows faintly in the sunlight - fine as powder, warm underfoot, and eerily perfect. I've gathered a handful, just as Maëline asked. Time to bring it home.

**Item Given**:

* `1x Pure Sand from Crystal Cove` (custom item, uncraftable)

**Auto-starts next quest: “Return to the Atelier”**

---

### QUEST 2: **Return to the Atelier**

**Quest Log (Objective Text)**:
I've collected the sand Maëline needs. Now I must return to the Atelier de la Verrière in Rivermarch and hand it over.

**Objective**:

* Go back to the **Atelier de la Verrière**
  *(Location trigger: inside/near the workshop)*

**On Completion**:
The journey's done. From the dune to the cliffs - all for a handful of perfect sand. Hopefully, it was worth it to her.

**Auto-starts final step: “Deliver the Sand”**

---

### QUEST 3: **Deliver the Sand**

**Quest Log (Objective Text)**:
Now that I'm back at the Atelier, I just need to speak to Maëline and give her the sand.

**Objective**:

* Have `1x Pure Sand from Crystal Cove` in inventory
* Talk to Maëline

**Completion Text (before dialogue appears)**:
She takes the vial carefully, holding it to the light. A quiet smile crosses her face - something between gratitude and reverence. The glass this will make… she'll remember who brought it.
