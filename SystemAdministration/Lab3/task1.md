# Task 1 – Examine Existing User and Group Information

## 1. Display user ID and group ID

```bash
id labuser
```

Displays the user's UID, primary GID and supplementary groups.

## 2. Display group memberships

```bash
groups labuser
```

Displays all groups associated with `labuser`.

## 3. Examine the passwd file

```bash
cat /etc/passwd
```

Displays user account information.

```bash
grep labuser /etc/passwd
```

Displays the account entry for `labuser`.

## 4. Examine the group file

```bash
cat /etc/group
```

Displays system group information.

## 5. Account details and group information

```bash
getent passwd labuser
getent group
id labuser
```

Displays account details and group information associated with the system.