# tgbot database description

* [Table of bot users `accounts`](#table-of-bot-users-accounts)
* [Table of goods `goods`](#table-of-goods-goods)
* [Table of transactions `transaction_history`](#table-of-transactions-transaction_history)

### Table of bot users `accounts`
```sql
create table accounts
     (
     acc_id    INT unsigned NOT NULL AUTO_INCREMENT, # Uniqe id for the record
     acc_tg_id VARCHAR(150) NOT NULL,                # Telegram user id
     acc_tg_username VARCHAR(150) NOT NULL,          # Telegram username
     acc_balance INT unsigned NOT NULL DEFAULT 0,    # User balance 
     PRIMARY KEY (acc_id)                            # Make acc_id the primary key
     );
```

```
+-----------------+--------------+------+-----+---------+----------------+
| Field           | Type         | Null | Key | Default | Extra          |
+-----------------+--------------+------+-----+---------+----------------+
| acc_id          | int unsigned | NO   | PRI | NULL    | auto_increment |
| acc_tg_id       | varchar(150) | NO   |     | NULL    |                |
| acc_tg_username | varchar(150) | NO   |     | NULL    |                |
| acc_balance     | int unsigned | NO   |     | 0       |                |
+-----------------+--------------+------+-----+---------+----------------+
```

### Table of goods `goods`
```sql
create table goods
     (
     good_id        INT unsigned NOT NULL AUTO_INCREMENT,    # Unique id for the record
     good_descr     VARCHAR(150) NOT NULL,                   # Name or description of a good or item
     good_price     INT unsigned NOT NULL,                   # Price for count 1
     good_left      INT unsigned NOT NULL,                   # How many items left
     good_available INT unsigned NOT NULL,                   # 1 - available for buying, 0 - not available
     PRIMARY KEY    (good_id)                                # Make the good_id a primary key
     );
```
```
+----------------+--------------+------+-----+---------+----------------+
| Field          | Type         | Null | Key | Default | Extra          |
+----------------+--------------+------+-----+---------+----------------+
| good_id        | int unsigned | NO   | PRI | NULL    | auto_increment |
| good_descr     | varchar(150) | NO   |     | NULL    |                |
| good_price     | int unsigned | NO   |     | NULL    |                |
| good_left      | int unsigned | NO   |     | NULL    |                |
| good_available | int unsigned | NO   |     | NULL    |                |
+----------------+--------------+------+-----+---------+----------------+

```

### Table of transactions `transaction_history`
```sql
create table transaction_history
     (
     tra_id            INT unsigned NOT NULL AUTO_INCREMENT,    # Unique id for the record
     tra_sum           INT NOT NULL,                            # Sum of transaction, can be positive or negative
     tra_descr         VARCHAR(150) NOT NULL,                   # Description of transactin, for example, what was bougt
     tra_acc_id        INT unsigned NOT NULL,                   # id of a user who made a transaction from table accounts
     tra_method        INT unsigned NOT NULL,                   # 0 - bot balance, 1 - qiwi
     tra_date          TIMESTAMP NOT NULL,                      # date and time when transaction happened
     PRIMARY KEY       (tra_id)                                 # Make tra_id the primary key
     );
```
```
+------------+--------------+------+-----+---------+----------------+
| Field      | Type         | Null | Key | Default | Extra          |
+------------+--------------+------+-----+---------+----------------+
| tra_id     | int unsigned | NO   | PRI | NULL    | auto_increment |
| tra_sum    | int          | NO   |     | NULL    |                |
| tra_descr  | varchar(150) | NO   |     | NULL    |                |
| tra_acc_id | int unsigned | NO   |     | NULL    |                |
| tra_method | int unsigned | NO   |     | NULL    |                |
| tra_date   | timestamp    | NO   |     | NULL    |                |
+------------+--------------+------+-----+---------+----------------+

```