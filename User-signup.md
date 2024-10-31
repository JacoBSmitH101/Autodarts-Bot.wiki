
# Autodarts Bot Tournament Sign-Up Guide

This guide provides an overview of the tournament sign-up process in the Autodarts bot, which allows users to register for tournaments on Challonge, retrieve their Autodarts profile data, and log relevant information in a local SQLite database. The process is handled through the `/sign-up` command.

## Command Overview

The `/sign-up` command enables users to register for a tournament with the following options:

- **tournament**: The name of the tournament to join (required).
- **autodart-profile-url**: URL to the user’s Autodart profile (required).
- **test_user_id**: (Optional) An alternative user ID, useful for testing purposes.

## Sign-Up Workflow

### Step 1: Input Gathering
The command first collects the `tournament` name, `autodart-profile-url`, and (optionally) a `test_user_id`.

### Step 2: Autodarts Profile Retrieval
The bot uses the `autodart-profile-url` to gather details from the user's Autodarts profile. This includes the username and their latest 100-leg average.

### Step 3: Database Check and Update
The bot checks the local SQLite database to see if the user already exists. If not, it adds the user to the database with the collected details, such as their Discord ID, Autodarts username, and average score. If the user is already in the database, it updates their information as needed.

### Step 4: Tournament Registration on Challonge
Once the user’s profile is verified and saved in the local database, the bot registers the user in the specified tournament on Challonge. This step requires a valid Challonge API key and the tournament ID.

### Step 5: Participant Entry in Database
The bot updates the `Participants` table in the SQLite database to keep track of the user’s registration in the tournament. It links the user with the tournament ID, allowing the bot to track each user’s participation.

### Step 6: Confirmation and Feedback
After successfully registering the user, the bot sends a confirmation message to the user, including their Autodarts username, tournament name, and 100-leg average. The message ensures the user knows their registration was successful and provides key details for reference.

---

This guide outlines the key stages of the tournament sign-up process within the Autodarts bot. Ensure that environment variables, such as the API key and database file paths, are configured correctly for smooth operation.
