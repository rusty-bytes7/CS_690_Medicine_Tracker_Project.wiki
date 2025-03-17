# Welcome to the CS 690 Medicine Tracker Project wiki!
### **Scenario:** 
"<u>_A Day in the Life of Rachel_</u>

_Morning_

Rachel starts her day by taking her usual morning pill. She glances at the bottle and realizes it’s almost empty. “Didn’t I just refill this?” she wonders, trying to remember when she last bought more.

She scribbles “refill prescription” on a sticky note and hopes she doesn’t forget it this time.

 

_Late Morning_

While at work, Rachel feels a slight headache coming on. She wonders if it’s because she forgot to take her vitamins yesterday. “Did I skip it, or did I take it in the afternoon?” she thinks, scrolling through her calendar for clues.

 

_Lunch_

During lunch, Rachel chats with her friend Eric, who mentions how they use an app to track their medications. “It reminds me when to take them and even tells me when I’m running low,” Eric says. Rachel nods, thinking it sounds useful but worries it might be overcomplicated.

 

_Afternoon_

Rachel gets a text from her mom asking about a shared vitamin regimen. “What dosage are you taking again?” her mom asks. Rachel opens the kitchen drawer in her mind, trying to remember which vitamin she increased last month. “I really need to write this stuff down somewhere,” she mutters.

 

_Evening_

Back home, Rachel flips through her notebook, hoping to find where she wrote down her last refill dates. Instead, she finds grocery lists and random doodles. She sighs, realizing there’s no clear way to track what she’s taking, when, or how much.

As she brushes her teeth, she thinks, “There has to be a simpler way to keep all this organized.”"


***
### **Business Requirement:**
Provide users with an easy-to-use digital solution for tracking medications and supplements for multiple family members and pets, ensuring they take the right dosage at the right time, receive refill reminders, and have quick access to medication history.

***
### **Use Cases:**
* Functional and Non-functional Requirements as issues (with priority labels) with links here
* Use Case 1: Medication and Supplement Tracking
  * Actors: Primary user and medication tracker system
  * Preconditions: User has properly installed application/program
  * Trigger: User realizes they need a better way to track their medications and/or supplements
  * Main Flow:
    1. User opens application and adds details for morning pill and vitamin, including name, dosage, frequency, refill schedule
    1. Marks medication as "taken" in app
    1. App sends reminders when to take next medication
    1. The next day, user wonders if they forgot to take a dose- they open the app, review history, and see they missed a dose
    1. The app detects the user is running low on a prescription based on number of doses logged- once a prescription is picked up, the app can be reset to a new countdown
  * Alternative flow:
  * Post Conditions:


***
### **Constraints:**
Must use .NET version 8 and produce a console project as the user interface.

***
### **Prototype:**