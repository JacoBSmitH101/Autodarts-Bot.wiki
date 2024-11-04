
# Database Schema Documentation

This document describes the database schema for the Autodarts Bot Project. The database supports user management, tournament handling, match details, and statistics tracking.

## Tables Overview

### 1. Matches
This table holds information on individual matches within a tournament.

| Column              | Type       | Description |
|---------------------|------------|-------------|
| autodarts_match_id  | STRING     | Unique identifier for the match in the Autodarts system. |
| challonge_match_id  | INTEGER    | Unique identifier for the match in the Challonge system. |
| group_id            | INTEGER    | ID for the group the match is part of. |
| match_id            | INTEGER    | Primary ID for the match. |
| player1_confirmed   | BOOLEAN    | Confirmation status of player 1. |
| player1_id          | STRING     | Unique ID for player 1. |
| player1_score       | INTEGER    | Score of player 1. |
| player2_confirmed   | BOOLEAN    | Confirmation status of player 2. |
| player2_id          | STRING     | Unique ID for player 2. |
| player2_score       | INTEGER    | Score of player 2. |
| state               | STRING     | Current state of the match (e.g., "open", "complete"). |
| suggested_play_order| INTEGER    | Suggested order of play for the match. |
| tournament_id       | INTEGER    | Foreign key linking to the `Tournaments` table. |
| updated_at          | TIMESTAMP  | Last update timestamp for this match. |
| winner_id           | STRING     | ID of the winning player. |

### 2. Participants
Tracks participants in each tournament.

| Column              | Type       | Description |
|---------------------|------------|-------------|
| challonge_id        | INTEGER    | Unique ID for the participant in Challonge. |
| group_id            | INTEGER    | Group ID to which the participant belongs. |
| joined_at           | TIMESTAMP  | Date and time the participant joined the tournament. |
| participant_id      | INTEGER    | Unique ID for the participant in this database. |
| status              | STRING     | Status of the participant (e.g., "confirmed"). |
| tournament_id       | INTEGER    | Foreign key linking to the `Tournaments` table. |
| user_id             | STRING     | Foreign key linking to the `Users` table. |

### 3. Stats
Stores performance statistics for players in each match.

| Column              | Type       | Description |
|---------------------|------------|-------------|
| average             | INTEGER    | Average score of the player. |
| average_until_170   | INTEGER    | Average score until the player reaches 170 points. |
| best_checkout       | INTEGER    | Highest checkout score achieved. |
| checkout_percent    | INTEGER    | Percentage of successful checkouts. |
| darts_thrown        | INTEGER    | Number of darts thrown by the player. |
| first_9_average     | INTEGER    | Average score in the first 9 darts. |
| match_id            | INTEGER    | Foreign key linking to the `Matches` table. |
| points_100_plus     | INTEGER    | Number of scores over 100. |
| points_140_plus     | INTEGER    | Number of scores over 140. |
| points_170_plus     | INTEGER    | Number of scores over 170. |
| points_180          | INTEGER    | Number of 180 scores achieved. |
| points_60_plus      | INTEGER    | Number of scores over 60. |
| tournament_id       | INTEGER    | Foreign key linking to the `Tournaments` table. |
| user_id             | STRING     | Foreign key linking to the `Users` table. |

### 4. Tournaments
Contains information about each tournament.

| Column              | Type       | Description |
|---------------------|------------|-------------|
| challonge_id        | INTEGER    | Unique ID for the tournament in Challonge. |
| created_at          | TIMESTAMP  | Date and time when the tournament was created. |
| end_date            | DATE       | End date of the tournament (nullable). |
| name                | STRING     | Name of the tournament. |
| start_date          | DATE       | Start date of the tournament. |
| status              | STRING     | Current status of the tournament (e.g., "pending"). |
| tournament_id       | INTEGER    | Primary ID for the tournament. |

### 5. Users
This table stores information about users across platforms.

| Column              | Type       | Description |
|---------------------|------------|-------------|
| autodarts_id        | STRING     | Unique ID of the user in Autodarts. |
| autodarts_name      | STRING     | Username in Autodarts. |
| avg                 | FLOAT      | Average score of the user. |
| challonge_id        | INTEGER    | ID of the user in Challonge (nullable). |
| created_at          | TIMESTAMP  | Date and time when the user was created. |
| discord_tag         | STRING     | Discord tag of the user. |
| updated_at          | TIMESTAMP  | Last update timestamp for this user. |
| user_id             | STRING     | Primary ID for the user. |

---

## Relationships Summary

- **Users ↔ Participants**: Linked through `user_id` to track which users participate in which tournaments.
- **Participants ↔ Tournaments**: Each participant is linked to a tournament via `tournament_id`.
- **Matches ↔ Tournaments**: Each match belongs to a tournament, linked by `tournament_id`.
- **Stats ↔ Users**: Performance stats are tracked per user in each match.
- **Matches ↔ Users**: Player IDs link users to specific matches.

## Notes
- `NULL` values in specific columns (like `autodarts_match_id`, `challonge_id`, and `winner_id`) denote optional or pending information.
- Timestamps are in UTC.

This structure provides a flexible and scalable way to track users, tournaments, and match data across multiple competitions.
