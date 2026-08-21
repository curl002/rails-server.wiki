### **Rails - Config & First Migration**

The same Publish/Subscribe pattern can be achieved with Rails through migration files and raw SQL.

`config/database.yml`

```yaml
development:
  primary:
    adapter: postgresql
    database: website
    username: postgres
    password: your_password
    host: localhost

  game_accounts:
    adapter: postgresql
    database: game_accounts
    username: postgres
    password: your_password
    host: localhost
    migrations_paths: db/game_accounts_migrate
```

### **Website / Primary Database**

Generate the migration:

```bash
bin/rails generate migration CreateAccounts
```

Migration:

```ruby
class CreateAccounts < ActiveRecord::Migration[7.1]
  def change
    create_table :accounts, id: false do |t|
      t.bigint :user_id, null: false, primary_key: true
      t.bigint :item_ids, array: true, default: []
      t.bigint :subscription_ids, array: true, default: []

      # other columns 1
      # other columns 2
      # other columns 3
    end
  end
end
```

Run:

```bash
bin/rails db:migrate
```

This creates the `accounts` table which will be subscribed to.

### **Rails - Publication Pattern**

Create the publication migration file:

```bash
bin/rails generate migration CreateGameReplicationPublication
```

The document's migration uses SQL through `execute` to create the PostgreSQL database role, permissions, and publication:

```ruby
class CreateGameReplicationPublication < ActiveRecord::Migration[7.1]
  def up
    execute <<~SQL
      CREATE ROLE game_replication
      WITH LOGIN REPLICATION PASSWORD 'some_password';
    SQL

    execute <<~SQL
      GRANT CONNECT ON DATABASE website TO game_replication;
    SQL

    execute <<~SQL
      GRANT USAGE ON SCHEMA public TO game_replication;
    SQL

    execute <<~SQL
      GRANT SELECT ON TABLE accounts TO game_replication;
    SQL

    execute <<~SQL
      CREATE PUBLICATION website_to_game_pub
      FOR TABLE accounts (
        user_id,
        item_ids,
        subscription_ids
      );
    SQL
  end

  def down
    execute "DROP PUBLICATION IF EXISTS website_to_game_pub;"
    execute "DROP ROLE IF EXISTS game_replication;"
  end
end
```

**Note**: We are using `rolify` for application-level roles, but it cannot handle native PostgreSQL server database roles created through `CREATE ROLE` so we need SQL.

### **Rails - Mirror Database**

For the `game_accounts` mirror database, specify the database when creating the migration:

```bash
bin/rails generate migration CreateAccounts --database game_accounts
```

Migration:

```ruby
class CreateAccounts < ActiveRecord::Migration[7.1]
  def change
    create_table :accounts, id: false do |t|
      t.bigint :user_id, null: false, primary_key: true
      t.bigint :item_ids, array: true, default: []
      t.bigint :subscription_ids, array: true, default: []
    end
  end
end
```

Run:

```bash
bin/rails db:migrate:game_accounts
```

**Note**: We're doing `db:migrate:game_accounts` instead of `db:migrate` this time -- the migration needs to run on the `game_accounts` database.

### **Rails - Subscription Pattern**

Create the subscription migration file:

```bash
bin/rails generate migration CreateWebsiteSubscription
```

SQL commands for the subscription pattern:

```ruby
class CreateWebsiteSubscription < ActiveRecord::Migration[7.1]
  disable_ddl_transaction!

  def up
    execute <<~SQL
      CREATE SUBSCRIPTION website_accounts_sub
      CONNECTION 'host=10.0.0.10 port=5432 dbname=website user=game_replication password=some_password'
      PUBLICATION website_to_game_pub;
    SQL
  end
end
```