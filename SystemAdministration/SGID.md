# SGID (Set Group ID) in Linux

SGID is a special permission bit in Linux. Its behaviour depends on whether it is applied to a **directory** or an **executable file**.

## 1. SGID on directories

When SGID is enabled on a directory, newly created files and subdirectories inherit the **group ownership of the parent directory**.

**Example**

```bash
mkdir shared
chgrp developers shared
chmod 2775 shared
```

Check permissions:

```bash
ls -ld shared
```

Output:

```
drwxr-sr-x 2 root developers ... shared
```

**Explanation:**

- `2` → SGID bit enabled
- `root` → directory owner
- `developers` → directory group
- `rwx` → owner permissions
- `r-s` → group permissions with SGID
- `r-x` → others permissions

**What happens when Kine creates a file?**

Kine's primary group is `sudo` (GID 27).

But when Kine creates a file inside `shared`:

```bash
touch random.c
```

The file gets:

```
-rw-r--r-- 1 Kine developers ... random.c
```

Notice that the group is `developers`, not `sudo`.

**Reason:** The directory has SGID enabled, so the new file inherits its group ownership.

## 2. SGID on executable files

When SGID is enabled on an executable, the program runs with the **effective GID of the executable's group**.

**Example**

Your user and group information:

| Property | Value |
|---|---|
| Kine UID | 1002 |
| Kine primary GID | 27 (sudo) |
| Developers GID | 1001 |

First, change the executable's ownership:

```bash
sudo chown root:developers random
```

Enable SGID:

```bash
sudo chmod 2755 random
```

Check:

```bash
ls -l random
```

Output:

```
-rwxr-sr-x 1 root developers ... random
```

Now execute it as Kine:

```bash
./random
```

Your C program uses:

```c
getuid()
geteuid()
getgid()
getegid()
```

Output:

```
User id : 1002
Effective user id : 1002
Group id : 27
Effective group id : 1001
```

**Why did the effective GID change?**

Normally, Kine executes a program with:

- Real GID = 27
- Effective GID = 27

But the executable belongs to the `developers` group and has SGID enabled.

Therefore:

- Real GID remains 27.
- Effective GID becomes 1001.

This allows the program to access resources permitted to the `developers` group, subject to normal Linux permissions.

## 3. SGID permission syntax

| Command | Meaning |
|---|---|
| `chmod 2775 directory` | Enable SGID on directory |
| `chmod 2755 executable` | Enable SGID on executable |
| `chmod g+s filename` | Enable SGID |
| `chmod g-s filename` | Disable SGID |
| `chgrp developers filename` | Change group ownership |

## 4. Important differences

| Feature | SGID on directory | SGID on executable |
|---|---|---|
| Purpose | Group inheritance | Effective group identity |
| Affects | Newly created files and directories | Running process |
| Changes file group? | Yes | No |
| Changes effective GID? | No | Yes |

## 5. Important observations

- SGID on a directory does not automatically enable SGID on files created inside it.
- SGID on an executable does not change the real GID.
- The executable must have an appropriate group ownership for the intended effective GID.
- Linux may ignore SGID execution on filesystems mounted with the `nosuid` option.
- SGID execution applies to executable binaries; Linux generally ignores SUID/SGID bits on scripts for security reasons.

## One-line revision

- **SGID directory:** Newly created files inherit the directory's group.
- **SGID executable:** The running process gets the executable's group as its effective GID.
