
# `/add-tournament` Command Documentation

The `/add-tournament` command allows admins to add a tournament from Challonge to the bot's database using a Challonge ID.

## Command Usage

```markdown
/add-tournament challonge_id: [challonge_tournament_id]
```
**Options**:
- **`challonge_id`**: (Required) The ID of the tournament on Challonge.

## Description

This command:
1. Takes a Challonge ID as input.
2. Fetches tournament details from Challonge using the Challonge API.
3. Adds the tournament data to the `Tournaments` table in the bot's local database.

### Example Usage

To add a tournament with the Challonge ID `12345`, use:
```markdown
/add-tournament challonge_id: 12345
```

### Example Response

On successful addition, the bot will respond with:
> Tournament **[tournament_name]** has been successfully created in the database!

## Requirements

This command requires:
- A valid Challonge API key in the environment file (`.env`).
- The **sqlite3** library for database operations.

---

This command is part of the Autodarts Bot, enabling streamlined tournament management. Refer to the bot's documentation for more commands and usage details.
