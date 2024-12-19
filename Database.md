Variables surrounded by '{}' are requierd.

# Procedures

## Register New User

Creates a new user.

``` sql
CALL register_new_user({username}, {password hash}, {salt})
```

```python
cursor.callproc("register_new_user", ({username}, {hash}, {salt}))
```
  
## Update User Auth

Updates the password hash, salt and last login, call at every login

``` sql
CALL update_user_auth({uid}, {salt})
```

```python
cursor.callproc("update_user_auth", ({uid}, {salt}))
```
  
## Reset conversation

Deletes all messages and graphs for a conversation.

``` sql
CALL reset_conversation({cid})
```

```python
cursor.callproc("reset_conversation", ({cid}, ))
```
  
## Register new user

Registers a new user.

``` sql
CALL register_new_user({username}, {password_hash}, {salt})
```

```python
cursor.callproc("register_new_user", ({username}, {password_hash}, {salt}))
```
  
## Delete user

Deletes a user and all the conversations with it.

``` sql
CALL delete_user({uid})
```

```python
cursor.callproc("delete_user", ({uid},))
```
  
## Delete conversation

Completely removes a conversation.

``` sql
CALL delete_conversation({cid},)
```

```python
cursor.callproc("delete_conversation", ({cid},))
```
  
## Delete all conversations

Deletes all the users conversations.

``` sql
CALL delete_all_conversations({uid},)
```

```python
cursor.callproc("delete_all_conversations", ({uid},))
```
  
## create_conversation

Creates a new conversation for the user.

``` sql
CALL create_conversation({uid}, {title}, {out_cid})
```

```python
cursor.callproc("create_conversation", ({uid}, {title}, {out_cid}))
```
  
## Add message

Adds a new message to the conversation.

``` sql
CALL add_message({message}, {role}, {cid})
```

```python
cursor.callproc("add_message", ({message}, {role}, {cid}))
```

## Add data point

Adds a new data point to a graph.

``` sql
CALL add_data_point({cid}, {name}, {value})
```

```python
cursor.callproc("add_data_point", ({cid}, {name}, {value}))
```

# Tables

All the different tables used in the applications database.

## User

Table containing all user credentials.

- **created**: date and time of creation, *datetime*.
- **last_login**: date and time of last login, *datetime*.
- **username**: users name, *varchar(40)*.
- **password_hash**: hashed password, *varchar(100)*.
- **salt**: salt for the password, *varchar(16)*.
- ***uid***: user id, *varchar(36)*.

## Conversation

Table containing all conversations.

- **title**: conversation title, *varchar(64)*
- ***cid***: conversation id, *varchar(36)*
- ***uid***: user id, *varchar(36)*

## Message

Table containing all messages.

- **role**: role of the sender (user, assistant, system, ...), *varchar(24)*
- **text**: message text, *varchar(12288)*
- ***index***: message index in conversation, *int*
- ***cid***: conversation id, *varchar(36)*

## Graph

Table containing all graphs.

- **value**: column value, *int*
- ***name***: data point name, *varchar(64)*
- ***cid***: conversation id, *varchar(36)*