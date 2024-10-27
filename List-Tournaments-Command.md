
# `/list-tournaments` Command Documentation

The `/list-tournaments` command displays a list of all tournaments currently stored in the bot's local database, along with key details about each tournament.

## Command Usage

```markdown
/list-tournaments
```
This command does not require any additional options.

## Description

This command:
1. Fetches all tournaments from the bot's database.
2. Displays an embedded list of tournaments with relevant information, including:
   - **Tournament Name**
   - **Status**: User-friendly format, e.g., "In Progress" or "Pending"
   - **Start and End Dates**
   - **Participant Count**

Each tournament entry includes details like the name, status, participant count, and start and end dates for easy reference.

### Example Response

Here’s an example of how the response might look:

```markdown
**Tournaments List**
**Tournament Name:** Season 2 Championship
**Status:** In Progress
**Start Date:** 2024-01-05
**End Date:** 2024-01-15
**Participants:** 10

**Tournament Name:** Monthly Knockout
**Status:** Pending
**Start Date:** TBD
**End Date:** TBD
**Participants:** 5
```

## Requirements

This command uses:
- **SQLite database**: The `Tournaments` table must be set up in the database.
- **Discord bot permissions**: Ensure the bot has permission to send messages and embed content in the channel.

---

This command is part of the Autodarts Bot, enabling streamlined tournament management. Refer to the bot's documentation for more commands and usage details.
