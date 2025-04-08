# Console Medication Tracker - User Guide

## What This App Does
This application helps you keep track of medications and supplements for yourself, family members, or pets. You can add medication info, set reminders, view current medications, and export your list to a text file for safekeeping or sharing.

---

## Getting Started

### ✅ Requirements
- .NET 6.0 or later installed  
- A terminal or command prompt

### How to Run
1. Open your terminal.
2. Navigate to the folder where the app is stored.
3. Run the application using:

```bash
dotnet run
```

---

## Main Menu Options

You'll see a menu like this:

```
What would you like to do?

1. Add a medicine and dosage
2. Add a reminder for a medication
3. Remove or edit a medicine and dosage
4. View medicines and dosages
5. View reminders
6. View all information in a table
7. Exit
```

Use arrow keys to select your option.

---

## Features

### 1. Add a Medicine
- Enter name, dosage (e.g. 2 pills), frequency (e.g. daily), and time of day.
- Medication is saved to your personal database.

### 2. Add a Reminder
- Choose an existing medication.
- Set a specific reminder time.

### 3. Remove or Edit a Medicine
- Select the medication you want to modify or delete.
- Follow prompts to update info or confirm deletion.

### 4 & 5. View Info
- See a list of current medications and reminders.
- Information is displayed in a clear table-like format.

### 6. View Full Table
- Displays all data: medication name, dosage, time, reminder (if set).
- This feature is not yet fully implemented.

---

## Troubleshooting

- **App won’t run?** Make sure you have the correct .NET version installed.