
# Sign-Up Command Documentation

The `/sign-up` command allows users to sign up for an ongoing tournament, linking their autodarts and (optionally) Challonge usernames. This command includes an autocomplete feature for selecting an active tournament from the database.

## Command Usage

```markdown
/sign-up
```
**Options**:
- **`tournament`**: (Required) Select a tournament to sign up for. Available tournaments are fetched from the database and presented as autocomplete options.
- **`autodart-username`**: (Required) Provide your Autodart username for linking.
- **`challonge-username`**: (Optional) Provide your Challonge username if you want to connect your account.

## Example

To sign up for a tournament, use:
```markdown
/sign-up tournament: [tournament name] autodart-username: [username] challonge-username: [optional_username]
```

### Example Reply

On successful sign-up, you will receive a confirmation message:
> You have successfully signed up for the tournament: [tournament_name]

## Autocomplete for Tournament Selection

When typing in the `tournament` field, active tournaments from the database will populate as suggestions to choose from. This feature allows users to quickly find and select an open tournament without knowing the exact name.

## Requirements

This command uses:
- **SQLite database**: The `Tournaments` table must contain a `pending` status for each active tournament.
- **Discord bot permissions**: Ensure the bot has permission to access slash commands and autocomplete interactions.

## Error Handling

If there’s an issue connecting to the database or retrieving the tournament list, the bot may respond with an error message. Ensure the database is correctly configured and accessible.

---

This documentation is part of the Autodarts Bot Wiki. Refer to other sections for more details on setup and command usage.

------

# User Existence Check and Update in Database

This document explains the logic for checking a user's existence in the `Users` table and updating their information if they are already registered.

## Logic Overview

1. **Check if the User Exists**:  
   When a user signs up, the bot checks if their `user_id` (Discord ID) is already present in the `Users` table. 
   - If the user does **not** exist, the bot inserts a new record for the user.
   - If the user **does** exist, the bot updates their `autodarts_name` to the latest provided value.

2. **Inserting a New User**:
   - If there is no existing record for the user, the bot inserts the following data into the `Users` table:
     - `user_id`: Discord user ID.
     - `discord_tag`: Discord username and tag (e.g., Username#1234).
     - `autodarts_name`: Provided Autodarts username.
     - `challonge_id`: NULL initially; updated upon successful integration with Challonge.
     - `created_at` and `updated_at`: Set to the current timestamp.
     - `avg`: User's average score.

3. **Updating an Existing User**:
   - If the user already exists in the `Users` table, only the `autodarts_name` field is updated to ensure the username is current.
   - The `updated_at` field is set to the current timestamp to record the time of the last update.

## SQL Code Snippet

The following SQL statements demonstrate the insertion and update logic used in the bot:

### Insert New User
```sql
INSERT INTO Users (user_id, discord_tag, autodarts_name, challonge_id, created_at, updated_at, avg)
VALUES (?, ?, ?, NULL, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP, ?)
```

### Update Existing User's Autodarts Name
```sql
UPDATE Users 
SET autodarts_name = ?, updated_at = CURRENT_TIMESTAMP
WHERE user_id = ?
```

---

This structure ensures that the user's information is up-to-date in the `Users` table, helping maintain accuracy across the bot's functions.

