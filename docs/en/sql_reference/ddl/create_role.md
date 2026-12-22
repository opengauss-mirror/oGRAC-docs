# CREATE ROLE

<!-- md-trans-meta sourceCommit=unknown translatedAt=2026-07-28T10:36:44.787Z pushedAt=2026-07-29T06:14:15.847Z -->

## Description

This statement is used to create a database role.

A role is a collection of permissions, including object privileges and system privileges. After database initialization is complete, the system automatically creates a set of predefined roles, which are essentially collections of permissions. The specific roles are as follows:

**DBA:**
This role cannot be deleted and has all system privileges.

**RESOURCE:**
This role has the privileges to create tables, sequences, stored procedures, functions, and triggers.

**CONNECT:**
This role has the privilege to connect to the database.

## Precautions

-- The relevant user must be granted the `CREATE ROLE` system privilege before executing this statement.
-- The role name must not duplicate any existing role name or user name in the database. Otherwise, an error will be reported.

## Syntax

CREATE ROLE role_name [ IDENTIFIED BY password [ ENCRYPTED ]]

## Parameter Description

- **role_name**: If the role name contains spaces or special characters other than #$_, the role name must be enclosed in backticks (``) or double quotation marks ("").

- **IDENTIFIED BY**: Sets a password for the role. Omitting this clause creates a role without a password.

- **password**: The role password. If you omit `ENCRYPTED`, the database checks the plaintext password against the following rules and encrypts it before storage.

  - The password must contain 8 to 64 printable ASCII characters. Semicolons (`;`) are prohibited.
  - It must include at least three character types from uppercase letters, lowercase letters, digits, and special characters (including spaces).
  - It must differ from both the role name and the reversed role name, ignoring case, and pass the password blacklist check.

- **ENCRYPTED**: Indicates that `password` is already encrypted. The database stores the supplied value directly and skips the plaintext password checks above.

## Examples

Create the `role_explorer` role and then drop it.

```sql
CREATE ROLE role_explorer;
DROP ROLE role_explorer;
```
