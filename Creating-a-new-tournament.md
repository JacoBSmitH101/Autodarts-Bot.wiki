
# Process for Creating a New Tournament

To create a new tournament and add it to the bot’s database, follow these steps:

## Step 1: Create the Tournament on Challonge
1. **Log in to your Challonge account**.
2. **Create a new tournament** by providing the necessary details (name, date, format, etc.).
3. Once created, note down the **Challonge ID** of your tournament, which can be found in the URL (e.g., `https://challonge.com/your_tournament_id`).

## Step 2: Use `/add-tournament` to Add the Tournament to the Bot's Database
1. In Discord, use the `/add-tournament` command:
   ```markdown
   /add-tournament challonge_id: [your_tournament_id]
   ```
2. The bot will fetch the tournament details from Challonge using the provided Challonge ID and add it to its local database.
3. On successful addition, the bot will confirm with a message like:
   > Tournament **[tournament name]** has been successfully created in the database!

## Step 3: Sign Up Participants
Once the tournament has been added to the database, participants can sign up using the `/sign-up` command.

---

Following these steps ensures your tournament is created and ready for participant registrations. Check the `/sign-up` documentation for further details.
