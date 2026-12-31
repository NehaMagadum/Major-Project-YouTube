# ER Diagram

![Image description](diagram.png)

## Entities

An entity represents a real-world object or concept for which data is stored in the database.

The project contains the following entities:

- **USER:** Stores user account and authentication information.
- **CHANNEL:** Stores channel details associated with a user.
- **VIDEO:** Stores uploaded video information.
- **LIKE:** Maintains records of users liking videos.
- **FOLLOW:** Maintains relationships between users.
- **COMMENT:** Stores comments and replies on videos.

## Attributes

Attributes are the properties or details associated with an entity.

Each entity contains attributes such as IDs, usernames, titles, descriptions, and timestamps.

## Keys

- **Primary Key (PK):** Uniquely identifies each record in a table.
- **Foreign Key (FK):** Establishes a relationship between two tables by referencing another table's primary key.

## Relationships

Relationships describe how entities are connected.

- **One-to-One:** One user can own one channel.
- **One-to-Many:** One channel can publish multiple videos.
- **One-to-Many:** One video can receive multiple likes.
- **One-to-Many:** One user can like multiple videos.
- **Self-Referencing Relationship:** Users can follow other users.
- **Self-Referencing Relationship:** Comments can have replies to other comments.
