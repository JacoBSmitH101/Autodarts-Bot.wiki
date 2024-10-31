# Autodarts Bot Database Schema

This schema is designed to support user management, tournaments, matches, and performance tracking within the Autodarts bot project. Below is the breakdown of each table, its purpose, and the key fields.

## 1. Users Table
The `Users` table stores information about each user, including identifiers for Discord and Autodarts, allowing tracking across platforms.

| Column         | Type       | Description                                          |
|----------------|------------|------------------------------------------------------|
| user_id        | BIGINT     | Primary key, unique user ID (e.g., Discord ID)       |
| discord_tag    | VARCHAR    | Discord tag (e.g., username#1234)                    |
| autodarts_name | VARCHAR    | User’s autodarts username                            |
| challonge_id   | INT        | Challonge participant ID (optional)                  |
| created_at     | TIMESTAMP  | When the user was added                              |
| updated_at     | TIMESTAMP  | Last update timestamp                                |
| autodarts_id   | VARCHAR    | Autodarts account ID                                 |

## 2. Tournaments Table
The `Tournaments` table holds details about each tournament, whether ongoing or past, with information sourced from Challonge.

| Column         | Type       | Description                                          |
|----------------|------------|------------------------------------------------------|
| tournament_id  | INT        | Primary key, unique tournament ID                    |
| challonge_id   | INT        | Challonge ID for the tournament                      |
| name           | VARCHAR    | Tournament name                                      |
| status         | VARCHAR    | Status (pending, in_progress, complete)              |
| start_date     | DATE       | Date the tournament starts                           |
| end_date       | DATE       | Date the tournament ends                             |
| created_at     | TIMESTAMP  | When the tournament was added                        |

## 3. Participants Table
The `Participants` table links users to tournaments, allowing for tracking of tournament entries and statuses.

| Column         | Type       | Description                                          |
|----------------|------------|------------------------------------------------------|
| participant_id | INT        | Primary key, unique participant ID                   |
| user_id        | BIGINT     | Foreign key to `Users.user_id`                       |
| tournament_id  | INT        | Foreign key to `Tournaments.tournament_id`           |
| challonge_id   | INT        | Challonge participant ID in this tournament          |
| status         | VARCHAR    | Status (confirmed, pending, eliminated)              |
| joined_at      | TIMESTAMP  | When the participant joined the tournament           |

## 4. Matches Table
The `Matches` table stores match details, linking to specific tournaments and participants.

| Column          | Type       | Description                                          |
|-----------------|------------|------------------------------------------------------|
| match_id        | INT        | Primary key, unique match ID                         |
| tournament_id   | INT        | Foreign key to `Tournaments.tournament_id`           |
| player1_id      | BIGINT     | Foreign key to `Users.user_id` for player 1          |
| player2_id      | BIGINT     | Foreign key to `Users.user_id` for player 2          |
| winner_id       | BIGINT     | Foreign key to `Users.user_id` for the winner        |
| challonge_match_id | INT     | Challonge match ID                                   |
| state           | VARCHAR    | Match state (pending, complete)                      |
| player1_score   | INT        | Score for player 1                                   |
| player2_score   | INT        | Score for player 2                                   |
| updated_at      | TIMESTAMP  | Last updated timestamp                               |

## 5. Stats Table
The `Stats` table stores individual player performance metrics within each match.

| Column            | Type       | Description                                       |
|-------------------|------------|---------------------------------------------------|
| user_id           | BIGINT     | Foreign key to `Users.user_id`                    |
| match_id          | INT        | Foreign key to `Matches.match_id`                 |
| tournament_id     | INT        | Foreign key to `Tournaments.tournament_id`        |
| average           | DECIMAL    | Player’s average score                            |
| average_until_170 | DECIMAL    | Player’s average until reaching 170               |
| first_9_average   | DECIMAL    | Average for first 9 darts                         |
| checkout_percent  | DECIMAL    | Percentage of successful checkouts                |
| darts_thrown      | INT        | Total darts thrown                                |
| best_checkout     | INT        | Highest checkout score                            |
| points_60_plus    | INT        | Counts of 60+ points scored                       |
| points_100_plus   | INT        | Counts of 100+ points scored                      |
| points_140_plus   | INT        | Counts of 140+ points scored                      |
| points_170_plus   | INT        | Counts of 170+ points scored                      |
| points_180        | INT        | Counts of 180 points scored                       |

## Relationships Summary
- **Users ↔️ Tournaments**: Linked through the `Participants` table to track which users have entered which tournaments.
- **Tournaments ↔️ Matches**: Each tournament has many matches. Matches link player1 and player2 to `Users`.

This structure provides a flexible, scalable way to track users, tournaments, and match data across multiple competitions.

## SQL Schema
Below is the SQL to create the tables:

```sql
CREATE TABLE Users (
    user_id BIGINT PRIMARY KEY,
    discord_tag VARCHAR(255),
    autodarts_name VARCHAR(255),
    challonge_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    autodarts_id VARCHAR(255)
);

CREATE TABLE Tournaments (
    tournament_id INT PRIMARY KEY AUTO_INCREMENT,
    challonge_id INT,
    name VARCHAR(255),
    status VARCHAR(50),
    start_date DATE,
    end_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Participants (
    participant_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT,
    tournament_id INT,
    challonge_id INT,
    status VARCHAR(50),
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (tournament_id) REFERENCES Tournaments(tournament_id)
);

CREATE TABLE Matches (
    match_id INT PRIMARY KEY AUTO_INCREMENT,
    tournament_id INT,
    player1_id BIGINT,
    player2_id BIGINT,
    winner_id BIGINT,
    challonge_match_id INT,
    state VARCHAR(50),
    player1_score INT,
    player2_score INT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (tournament_id) REFERENCES Tournaments(tournament_id),
    FOREIGN KEY (player1_id) REFERENCES Users(user_id),
    FOREIGN KEY (player2_id) REFERENCES Users(user_id),
    FOREIGN KEY (winner_id) REFERENCES Users(user_id)
);

CREATE TABLE Stats (
    user_id BIGINT,
    match_id INT,
    tournament_id INT,
    average DECIMAL(5, 2),
    average_until_170 DECIMAL(5, 2),
    first_9_average DECIMAL(5, 2),
    checkout_percent DECIMAL(5, 2),
    darts_thrown INT,
    best_checkout INT,
    points_60_plus INT,
    points_100_plus INT,
    points_140_plus INT,
    points_170_plus INT,
    points_180 INT,
    PRIMARY KEY (user_id, match_id, tournament_id),
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (match_id) REFERENCES Matches(match_id),
    FOREIGN KEY (tournament_id) REFERENCES Tournaments(tournament_id)
);
