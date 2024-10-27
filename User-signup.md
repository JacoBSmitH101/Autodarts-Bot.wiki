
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
