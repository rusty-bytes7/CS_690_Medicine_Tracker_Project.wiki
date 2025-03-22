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

* **Use Case 1: Medication and Supplement Tracking** [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/1)
  * Actors: Primary user and medication tracker system
  * Preconditions: User has properly installed application/program
  * Trigger: User realizes they need a better way to track their medications and/or supplements
  * Main Flow:
    1. User opens app and menu is displayed [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/7)
    1. User selects "Add medication"
    1. User adds dosage info, like quantity and unit of measurement (pills, mg, mL, etc.)
    1. App asks for frequency/user enters info (daily, weekly, etc.)
    1. App asks for time when medication should be taken and user enters info
    1. The medication confirms medication added and user taken to main menu [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/6)
  * Post Conditions:
    * Medication info added to text file or database [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/11)
    * User can view medication in application
* **Use Case 2: Track medication reminders**
  * Actors: Primary user and medication tracker system
  * Preconditions: User has properly installed application/program and has at least 1 medication stores in the database
  * Trigger: User wants to see their full list of reminders for their medications
  * Main Flow:
      1. User opens app and menu is displayed
      1. User selects "View medication reminders"
      1. User navigates to user for whom they want reminder info
      1. App displays list of reminders for medications
  * Post Conditions:
    * Database not changed, only viewed
* **Use Case 3: View overall medication list for a user** [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/2)
  * Actors: Primary user and medication tracker system
  * Preconditions: User has properly installed application/program and has at least 1 medication stored in the database
  * Trigger: User wants to see their full list of reminders for their medications [Requirment](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/3)
  * Main Flow:
      1. User opens app and menu is displayed
      1. User selects "View medication list"
      1. User navigates to user for whom they want medication info
      1. App displays list of medications
  * Post Conditions:
    * Database not changed, only viewed or exported [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/8)
* **Use Case 4: Remove or modify medication from list for a user** [Requirment](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/4)
    * Actors: Primary user and medication tracker system
    * Preconditions: User has properly installed application/program and has at least 1 medication stored in the database
    * Trigger: User wants to delete or modify a medication
    * Main Flow:
      1. User opens app and menu is displayed
      1. User selects "Delete or modify a medication"
      1. User navigates to user for whom they want to delete/modify medication
      1. App displays list of medications
      1. User selects medication they want
      1. App displays "modify or delete?" and user picks accordingly
      1. App performs correct action according to user input
    * Post Conditions:
      * Database correctly displays new list of meds
* **Use Case 5: Add pet's/family member's/child's medication to list** [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/5) [Requirement](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/12)
    * Actors: Primary user and medication tracker system, pet or child
    * Preconditions: User has properly installed application/program
    * Trigger: User wants to add a family member or pet to system
    * Main Flow:
        1. User opens app and menu is displayed
        1. User selects "Add medication for family member"
        1. User adds dosage info, like quantity and unit of measurement (pills, mg, mL, etc.)
        1. App asks for frequency/user enters info (daily, weekly, etc.)
        1. App asks for time when medication should be taken and user enters info
        1. The medication confirms medication added and user taken to main menu
    * Post Conditions:
        * Database correctly displays new list of meds for new member

* Other Requirements

[System should be easy to use](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/9)

[System should process user inputs quickly (Performance)](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/10)

[System should handle errors gracefully](https://github.com/rusty-bytes7/CS_690_Medicine_Tracker_Project/issues/13)

***
### **Constraints:**
Must use .NET version 8 and produce a console project as the user interface.

Project must be completed by April 25th, 2025.

***
### **Prototype:**
[![Untitled-2025-03-19-1506.png](https://i.postimg.cc/3JvQHqtH/Untitled-2025-03-19-1506.png)](https://postimg.cc/ZC4M8wkf)