
# Autodarts Bot Database Schema

This schema is designed to support user management, tournaments, matches, and performance tracking within the Autodarts bot project. Below is the breakdown of each table, its purpose, and the key fields.

---

## 1. Users Table

The `Users` table stores information about each user, including identifiers for Discord and Autodarts, allowing tracking across platforms.

| Column           | Type       | Description                                 |
|------------------|------------|---------------------------------------------|
| `user_id`        | BIGINT     | Primary key, unique user ID (e.g., Discord ID) |
| `discord_tag`    | VARCHAR    | Discord tag (e.g., username#1234)           |
| `autodarts_name` | VARCHAR    | User’s autodarts username                   |
| `challonge_id`   | INT        | Challonge participant ID (optional)         |
| `created_at`     | TIMESTAMP  | When the user was added                     |
| `updated_at`     | TIMESTAMP  | Last update timestamp                       |

---

## 2. Tournaments Table

The `Tournaments` table holds details about each tournament, whether ongoing or past, with information sourced from Challonge.

| Column            | Type       | Description                                |
|-------------------|------------|--------------------------------------------|
| `tournament_id`   | INT        | Primary key, unique tournament ID          |
| `challonge_id`    | INT        | Challonge ID for the tournament            |
| `name`            | VARCHAR    | Tournament name                            |
| `status`          | VARCHAR    | Status (pending, in_progress, complete)    |
| `start_date`      | DATE       | Date the tournament starts                 |
| `end_date`        | DATE       | Date the tournament ends                   |
| `created_at`      | TIMESTAMP  | When the tournament was added              |

---

## 3. Participants Table

The `Participants` table links users to tournaments, allowing for tracking of tournament entries and statuses.

| Column            | Type       | Description                                |
|-------------------|------------|--------------------------------------------|
| `participant_id`  | INT        | Primary key, unique participant ID         |
| `user_id`         | BIGINT     | Foreign key to `Users.user_id`             |
| `tournament_id`   | INT        | Foreign key to `Tournaments.tournament_id` |
| `challonge_id`    | INT        | Challonge participant ID in this tournament|
| `status`          | VARCHAR    | Status (confirmed, pending, eliminated)    |
| `joined_at`       | TIMESTAMP  | When the participant joined the tournament |

---

## 4. Matches Table

The `Matches` table stores match details, linking to specific tournaments and participants.

| Column           | Type       | Description                                      |
|------------------|------------|--------------------------------------------------|
| `match_id`       | INT        | Primary key, unique match ID                     |
| `tournament_id`  | INT        | Foreign key to `Tournaments.tournament_id`       |
| `player1_id`     | BIGINT     | Foreign key to `Users.user_id` for player 1      |
| `player2_id`     | BIGINT     | Foreign key to `Users.user_id` for player 2      |
| `winner_id`      | BIGINT     | Foreign key to `Users.user_id` for the winner    |
| `challonge_match_id` | INT    | Challonge match ID                               |
| `state`          | VARCHAR    | Match state (pending, complete)                  |
| `player1_score`  | INT        | Score for player 1                               |
| `player2_score`  | INT        | Score for player 2                               |
| `updated_at`     | TIMESTAMP  | Last updated timestamp                           |

---

## 5. Stats Table (Optional)

If tracking historical stats for users across tournaments, the `Stats` table allows for flexible storage.

| Column            | Type       | Description                                        |
|-------------------|------------|----------------------------------------------------|
| `stat_id`         | INT        | Primary key, unique stat ID                        |
| `user_id`         | BIGINT     | Foreign key to `Users.user_id`                     |
| `tournament_id`   | INT        | Foreign key to `Tournaments.tournament_id`         |
| `matches_played`  | INT        | Total matches played in the tournament             |
| `matches_won`     | INT        | Total matches won in the tournament                |
| `score`           | INT        | Total score points earned                          |
| `rank`            | INT        | Final rank in the tournament (if applicable)       |
| `created_at`      | TIMESTAMP  | When this stat record was created                  |

---

### Relationships Summary

- **Users ↔️ Tournaments**: Linked through the `Participants` table to track which users have entered which tournaments.
- **Tournaments ↔️ Matches**: Each tournament has many matches. Matches link `player1` and `player2` to `Users`.
- **Stats**: Optionally links users to their cumulative or tournament-specific stats.

This structure provides a flexible, scalable way to track users, tournaments, and match data across multiple competitions.
