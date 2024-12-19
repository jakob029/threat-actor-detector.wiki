Variables surrounded by '{}' are requierd.

# Procedures

<details>
<summary>Register New User</summary>

<br>

Creates a new user.

``` sql
CALL register_new_user({username}, {password hash}, {salt})
```

```python
cursor.callproc("register_new_user", ({username}, {hash}, {salt}))
```
  
</details>

<details>
<summary>Update User Auth</summary>

<br>

Updates the password hash, salt and last login, call at every login

``` sql
CALL update_user_auth({uid}, {salt})
```

```python
cursor.callproc("update_user_auth", ({uid}, {salt}))
```
  
</details>

<details>
<summary>Reset conversation</summary>

<br>

Deletes all messages and graphs for a conversation.

``` sql
CALL reset_conversation({cid})
```

```python
cursor.callproc("reset_conversation", ({cid}, ))
```
  
</details>

<details>
<summary>Register new user</summary>

<br>

Registers a new user.

``` sql
CALL register_new_user({username}, {password_hash}, {salt})
```

```python
cursor.callproc("register_new_user", ({username}, {password_hash}, {salt}))
```
  
</details>

<details>
<summary>Delete user</summary>

<br>

Deletes a user and all the conversations with it.

``` sql
CALL delete_user({uid})
```

```python
cursor.callproc("delete_user", ({uid},))
```
  
</details>

<details>
<summary>Delete conversation<summary>

<br>

Completely removes a conversation.

``` sql
CALL delete_conversation({cid},)
```

```python
cursor.callproc("delete_conversation", ({cid},))
```
  
</details>

<details>
<summary>delete_all_conversations</summary>

<br>

Deletes all the users conversations.

``` sql
CALL delete_all_conversations({uid},)
```

```python
cursor.callproc("delete_all_conversations", ({uid},))
```
  
</details>

<details>
<summary>create_conversation</summary>

<br>

Creates a new conversation for the user.

``` sql
CALL create_conversation({uid}, {title}, {out_cid})
```

```python
cursor.callproc("create_conversation", ({uid}, {title}, {out_cid}))
```
  
</details>

<details>
<summary>Add message</summary>

<br>

Adds a new message to the conversation.

``` sql
CALL add_message({message}, {role}, {cid})
```

```python
cursor.callproc("add_message", ({message}, {role}, {cid}))
```
  
</details>

<details>
<summary>Add data point</summary>

<br>

Adds a new data point to a graph.

``` sql
CALL add_data_point({cid}, {name}, {value})
```

```python
cursor.callproc("add_data_point", ({cid}, {name}, {value}))
```
  
</details>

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