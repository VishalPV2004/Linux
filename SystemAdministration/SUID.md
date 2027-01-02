# SUID (Set User ID) in Linux

## 1. The idea

Normally a program runs with the permissions of **the user who starts it**.
With SUID set on an executable, it runs with the permissions of **the file's owner**.

| ID | Meaning | With SUID |
|---|---|---|
| Real UID | Who started the program | Stays the caller |
| Effective UID | Whose permissions are checked | Becomes the file owner |

## 2. Set and remove

```bash
chmod u+s basic      # add SUID only
chmod u-s basic      # remove SUID
chmod 4755 basic     # numeric: the leading 4 is SUID  (-rwsr-xr-x)
```

> `chmod +s` sets **both** SUID and SGID (`-rwsr-sr-x`). Use `u+s` if you only want SUID.

## 3. Reading `ls -l`

SUID is shown in the owner's execute position.

| Permissions | SUID | Owner has `x` | Others have `x` | When another user (outside the group) runs it |
|---|---|---|---|---|
| `-rwsr-xr-x` | Yes | Yes | Yes | Runs as the **owner** |
| `-rwSr-xr-x` | Yes | No | Yes | Still runs as the **owner** |
| `-rwsr-xr--` | Yes | Yes | No | Cannot run it |
| `-rwxr-xr-x` | No | Yes | Yes | Runs as the caller |

- `s` = SUID **and** owner execute
- `S` = SUID **without** owner execute

**Key rule:** the caller needs execute permission from the class that applies to them (owner, group or others). A group member is judged by the group's `x`, not the others' `x`.

**About capital `S`:** it does *not* switch SUID off. The owner cannot run the file, but anyone else with execute permission still runs it with the owner's effective UID.

## 4. Walkthrough

Files are owned by `Kine`, group `sudo`.

| Step | Command | Result |
|---|---|---|
| 1 | `chmod +s basic` | `-rwsr-sr-x` (SUID and SGID) |
| 2 | `chmod -s basic` then `chmod u+s basic` | `-rwsr-xr-x` (SUID only) |
| 3 | `chmod o-x basic` | `-rwsr-xr--` (others cannot run it) |
| 4 | `chmod u-x basic` | `-rwSr-xr--` (owner cannot run it) |
| 5 | `chmod o+x basic` | `-rwSr-xr-x` |
| 6 | `su - vishal`, then `./basic` | Runs, with effective user `Kine` |

Step 6 prints only "Hello all", so the output does not show which user it ran as.

## 5. Prove it

`whoami.c`:

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("real UID: %d\n", getuid());
    printf("effective UID: %d\n", geteuid());
    return 0;
}
```

As `Kine`, in `/home/Kine`:

```bash
gcc whoami.c -o whoami_test
chmod 4655 whoami_test     # -rwSr-xr-x
```

As `vishal`:

```bash
/home/Kine/whoami_test     # real = vishal's UID, effective = Kine's UID
id -u Kine                 # compare the numbers
```

## 6. Why SUID sometimes does not work

You set the `s`, but the program still runs as you. Check these four things.

**a) The file is a script**
A script is a text file that another program (like `bash` or `python`) reads and runs. Linux ignores SUID on scripts, because letting them borrow the owner's power is easy to trick. SUID works on compiled programs, like your `basic`.

**b) The disk does not allow it**
A disk or USB drive can be attached (mounted) with a setting called `nosuid`. It means "ignore every SUID bit on this disk". To check:

```bash
findmnt -T basic -o OPTIONS      # look for the word nosuid
```

**c) The file was changed**
If someone changes the file's owner, or writes new content into it, Linux usually removes the `s`. This stops a changed program from keeping the old power. So after recompiling `basic`, run `ls -l` and set SUID again.

**d) The program gives the power back**
A program can choose to return to your own user. For example, if your C program uses `system("whoami")`, it starts a shell first, and some shells (like `bash`) drop the borrowed power on purpose. You may then see your own name, even though SUID is set.

## 7. Real example: changing your password

- Passwords are stored (scrambled) in the file `/etc/shadow`.
- Only `root`, the admin user, is allowed to change that file.
- But you can still change your own password. How?

```bash
ls -l /usr/bin/passwd      # -rwsr-xr-x root root
```

The `passwd` program belongs to `root` and has SUID. So:

1. You run `passwd`.
2. It runs with `root`'s power.
3. It checks who really started it (you), and lets you change **only your own** password.
4. It finishes, and the power is gone.

You never become `root` yourself. You only use one program that does one job for you.

## 8. Why SUID can be dangerous

A SUID program lends the owner's power to whoever runs it. If the owner is `root`, that is full control of the computer.

**The risk:** if the program can be made to do something it was not meant to do, the user does that thing as `root`.

**Example:** suppose a text editor had SUID `root`. Any user could open it and edit any file, including the password files. A shell with SUID is just as bad, since it is made for running any command.

***NOTE : Even if permissions have S for users, if others have permission to execute it they can execute it with owner's id as effective id, S does'nt mean we cant run it with owner's id anymore, only the owner cant run it***


- Add SUID only if there is no other way to do the job.
- Never add it to editors, shells, `python` or `find`.
- After practising, remove it: `chmod u-s basic`
- Now and then, list every SUID file and look for ones you don't expect:
  
```bash
find / -perm -4000 -type f 2>/dev/null
```
