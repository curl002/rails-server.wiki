# PostgreSQL Publish / Subscribe

**Question**: How can we mirror **website** information with the Publish/Subscribe pattern in SQL?

### **1. Create the Source Table**

In `website`, create an `accounts` table and populate it with a test user.

```sql
CREATE TABLE accounts (
    user_id BIGINT PRIMARY KEY,
    item_ids BIGINT[],
    subscription_ids BIGINT[]
);
```

```sql
INSERT INTO accounts (
    user_id,
    item_ids,
    subscription_ids
)
VALUES (
    1001,
    ARRAY[10, 20, 30],
    ARRAY[5, 6]
);
```

### **2. Create a Replication User / Role**

```sql
CREATE ROLE game_replication
WITH LOGIN REPLICATION PASSWORD 'some_password';
```

This creates a PostgreSQL user/role named `game_replication`.

- `CREATE ROLE game_replication` creates a PostgreSQL user/role named `game_replication`.
- `LOGIN` allows that role to connect to PostgreSQL.
- `REPLICATION` grants permission to establish PostgreSQL replication connections.
- `PASSWORD 'some_password'` sets the password.

### **3. Grant Read Permissions**

```sql
GRANT CONNECT ON DATABASE website TO game_replication;
GRANT USAGE ON SCHEMA public TO game_replication;
GRANT SELECT ON TABLE accounts TO game_replication;
```

### **4. Create the Publication**

```sql
CREATE PUBLICATION game_accounts_pub
FOR TABLE accounts (
    user_id,
    item_ids,
    subscription_ids
);
```

### **5. Create the Mirror Table**

In the `game_accounts` database, create the table containing the data that will be published:

```sql
CREATE TABLE accounts (
    user_id BIGINT PRIMARY KEY,
    item_ids BIGINT[],
    subscription_ids BIGINT[]
);
```

### **6. Create the Subscription**

```sql
CREATE SUBSCRIPTION website_accounts_sub
CONNECTION 'host=10.0.0.10 port=5432 dbname=website user=game_replication password=some_password'
PUBLICATION game_accounts_pub;
```

At this point, changes made to the `accounts` table in the original database should be reflected in the subscribed table.

**Note:** PostgreSQL supports concurrency and locks, so a pub/sub should not interfere with concurrent access.
