## Overview
### Gameplay
**Game speeds**

&nbsp;&nbsp;• 1x \
&nbsp;&nbsp;• 2x \
&nbsp;&nbsp;• 3x (fastest)

**"Legendary" items**

&nbsp;&nbsp;• Level 20 \
&nbsp;&nbsp;• Level 50  \
&nbsp;&nbsp;• Level 80 (max) 

**Note:** These types of items carry over from season to season. \
**Example:** A L20 item would be the best item available for level 20 (cutoff in the level 1-20 stage). \
\
**Level Stages:** Open up gradually, with players tentatively locked behind the ranges:

&nbsp;&nbsp;• Levels 1 to 20 \
&nbsp;&nbsp;• Levels 21 to 50 \
&nbsp;&nbsp;• Levels 51 to 80 \
\
**Note:** Consumables (boosters, bonuses etc) are sold on the website, and their effect declines the closer the player gets to the level cap.
## Technical Overview
### Database
This project uses Godot 3.5.1, Ruby on Rails and PostgreSQL.

The architecture:

```
              PostgreSQL
             /          \
            /            \
     Rails server      Godot server
         |                  |
     website/admin       game logic
                            |
                      Godot clients
```

The database schema looks like:\
\
**website**
```
accounts
purchases
subscription_ids
item_ids
square_tokens
...
```
**accounts** ← read-only mirror of the original accounts table
```
user_id (user id in the website database)
subscription_ids
item_ids
```

**world**
```
user_id
inventory
position
quest_stages
```

**Note:** There's a duplicate users table in both the website and game_accounts database. \
**Reason:** The server needs quick access to some of the user information ("legendary" weapons, subscriptions etc), so it cannot rely on the rails server. The rails server also needs this to display it on the website. There most likely is no way of implementing this without duplicating at least some of the user information. \
\
`↪` Enter Rails' **Publish/Subscribe**: If we need the information in both systems, PostgreSQL supports it through the Pub/Sub pattern.
### Examples:
**Purchase** \
\
Purchase loop:
```
Browser: User logs in
Rails: Returns authentication token
Browser: User enters pymt details & presses "purchase"
Rails: Processes purchase
Rails: Success method runs several transactions & notifies the Godot server:

User.process_purchase(item_id)
```

This runs on the Rails server and triggers several updates (see next item for more details).

**Purchase validation** \
\
After a successful purchase:
```
Square
↓
Rails
↓
Updates website.purchases
Updates website.item_ids or website.subscription_ids (or both)
↓
Updates game_inventory_cache.item_ids or game_inventory_cache.subscription_ids (or both)
↓
Sends HTTP request to Godot server for toasts
```

Reason: User registration, payments etc should go through the website for security. Godot's access to **website** information should be limited to what's in its **game_inventory_cache** mirror: user_id, subscription_ids and item_ids. \
\
**Important note:** Permissions are set at the database level, the extension **postgres_db.cpp** has only four registered methods:
```
register_method("open", &PostgresDB::open);
register_method("close", &PostgresDB::close);
register_method("is_connected", &PostgresDB::is_connected);
register_method("query", &PostgresDB::query);
```