# Sticky Bit in Linux

The Sticky Bit is a special permission bit used on directories to control who can **delete or rename files** inside them.

Even if multiple users have write permission on a directory, they cannot freely delete or rename each other's files when the Sticky Bit is enabled.

## 1. Example: Shared directory

Imagine a directory called `shared`:

```bash
mkdir shared
chmod 777 shared
```

**Without Sticky Bit:**

- Kine can create files.
- Vishal can create files.
- Kine can delete Vishal's files.
- Vishal can delete Kine's files.

This is because both users have write and execute permissions on the directory.

## 2. Enable Sticky Bit

```bash
chmod 1777 shared
```

Check permissions:

```bash
ls -ld shared
```

Output:

```
drwxrwxrwt 2 root root ... shared
```

Notice the `t` at the end.

- `1` → Sticky Bit enabled
- `rwx` → Owner permissions
- `rwx` → Group permissions
- `rwt` → Others permissions with Sticky Bit

## 3. What changes now?

Suppose:

1. Kine creates `kine.txt`.
2. Vishal creates `vishal.txt`.

With Sticky Bit enabled:

| Action | Allowed? |
|---|---|
| Kine deletes `kine.txt` | Yes |
| Kine deletes `vishal.txt` | No |
| Vishal deletes `vishal.txt` | Yes |
| Vishal deletes `kine.txt` | No |
| Root deletes either file | Yes |

The directory **owner** can also delete files regardless of file ownership.

## 4. Permission syntax

| Command | Meaning |
|---|---|
| `chmod 1777 directory` | Enable Sticky Bit |
| `chmod +t directory` | Enable Sticky Bit |
| `chmod -t directory` | Disable Sticky Bit |
| `ls -ld directory` | Check permissions |

## 5. Real-world example: `/tmp`

Linux's `/tmp` directory commonly has these permissions:

```
drwxrwxrwt
```

Why? Because multiple users and processes need to create temporary files there, but one user should not be able to delete another user's files.

## 6. Important observations

- Sticky Bit is primarily meaningful on directories.
- It restricts deletion and renaming, not file reading or writing.
- It does not prevent users from modifying files they have permission to modify.
- Root can bypass these restrictions.
- Lowercase `t` means the sticky bit is set and others have execute permission.
- Uppercase `T` means the sticky bit is set but others do not have execute permission.

## 7. What if capital T appears?

Capital `T` means:

- Sticky Bit is enabled.
- Others do not have execute (`x`) permission on the directory.

**Example:**

```bash
chmod 1766 shared
ls -ld shared
```

Output:

```
drwxrw-rwT 2 root root ... shared
```

Here:

- `1` → Sticky Bit enabled
- `rw-` → Others have read and write permissions
- `T` → Sticky Bit enabled, but others lack execute permission

**Important:** Without execute permission (`x`), others cannot access files inside the directory by name, even if they have read and write permissions.

| Symbol | Meaning |
|---|---|
| `t` | Sticky Bit enabled + others have execute |
| `T` | Sticky Bit enabled + others lack execute |

The same lowercase/uppercase convention applies to `s` and `S` for SUID and SGID.

## One-line revision

Sticky Bit on a directory: Only the file owner, directory owner, or root can delete or rename a file inside it.
