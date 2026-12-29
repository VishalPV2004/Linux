# Linux User and Group Administration

## 1. Monitoring Existing User Accounts

### List all users

```bash
cat /etc/passwd
```

### Display a particular user

```bash
getent passwd Kine
```

Output:

```text
Kine:x:1002:27:Forward Deployed engineer - Camera systems:/home/Kine:/bin/bash
```

### Check whether a user exists

```bash
id Kine
```

Output:

```text
uid=1002(Kine) gid=27(sudo) groups=27(sudo),1000(vboxuser)
```

### Understanding `/etc/passwd`

Each entry contains seven fields:

```text
username:password:UID:GID:GECOS:home_directory:login_shell
```

| Field | Value | Meaning |
|---|---|---|
| Username | Kine | Account name |
| Password | x | Password field |
| UID | 1002 | User ID |
| GID | 27 | Primary group ID |
| GECOS | Forward Deployed engineer - Camera systems | User description |
| Home | /home/Kine | Home directory |
| Shell | /bin/bash | Login shell |

---

## 2. Monitoring Groups

### List all groups

```bash
getent group
```

### Display a particular group

```bash
getent group sudo
```

Output:

```text
sudo:x:27:Kine,vishal
```

### Check which groups a user belongs to

```bash
groups Kine
```

Output:

```text
Kine : sudo vboxuser
```

### Understanding `/etc/group`

Each entry has four fields:

```text
group_name:password:GID:members
```

| Field | Value | Meaning |
|---|---|---|
| Group name | sudo | Group name |
| Password | x | Password field |
| GID | 27 | Group ID |
| Members | Kine,vishal | Group members |

### Detailed user and group information

```bash
id Kine
```

Output:

```text
uid=1002(Kine) gid=27(sudo) groups=27(sudo),1000(vboxuser)
```

- UID 1002: Kine's user ID.
- GID 27: Kine's primary group is sudo.
- Supplementary group: vboxuser.

---

## 3. Monitoring Passwords and Login Policies

### Check password status

```bash
sudo passwd -S Kine
```

Output:

```text
Kine P 12/29/2026 0 99999 7 -1
```

### View the shadow entry

```bash
sudo getent shadow Kine
```

Output:

```text
Kine:$y$j9T$rVFp9uWrrT.LUwxa8kFy0.$VuguhxwqBVMbfp.70BMdCfynODtT4Y8SpmkaOQi9/G.:20816:0:99999:7:::
```

### Check password expiry information

```bash
sudo chage -l Kine
```

---

## 4. Monitoring Login Activity

### Currently logged-in users

```bash
who
```

Output:

```text
Kine tty2 2026-12-29 21:41 (tty2)
Kine pts/1 2026-12-29 21:41
```

### Display only usernames of logged-in users

```bash
users
```

Output:

```text
Kine Kine
```

### Display previous login history

```bash
last
```

This displays previous login sessions, system reboots and session durations.

### Understanding terminal types

| Terminal | Meaning |
|---|---|
| `tty` | Virtual terminal |
| `pts` | Pseudo-terminal |
| `:0` | Graphical display session |

### Important observation

`who` displays login sessions.

When using:

```bash
su - Kine
```

you switch the current shell to Kine.

When using:

```bash
sudo -i
```

you enter a root shell inside your existing terminal.

These do not necessarily create separate login records.

---

## 5. Commands Practised

| Requirement | Command |
|---|---|
| List all users | `cat /etc/passwd` |
| Display a user | `getent passwd Kine` |
| Check user existence | `id Kine` |
| List all groups | `getent group` |
| Display a group | `getent group sudo` |
| Check user groups | `groups Kine` |
| Password status | `sudo passwd -S Kine` |
| View shadow entry | `sudo getent shadow Kine` |
| Current login sessions | `who` |
| Logged-in usernames | `users` |
| Login history | `last` |

---

## 6. Important Linux Account Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password information |
| `/etc/group` | Group information |
| `/etc/sudoers` | Sudo permissions |