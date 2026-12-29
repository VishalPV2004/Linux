# Task 2 – Account and Authentication

## 1. Display the passwd file

```bash
cat /etc/passwd
```

Displays all user account information.

## 2. Search for a user using grep

```bash
grep "vishal" /etc/passwd
```

Output:
```text
vishal:x:1000:1000:vboxuser,,,:/home/vishal:/bin/bash
```

## 3. List the /etc directory in long format

```bash
ls -l /etc/
```

Displays files and directories with permissions, ownership, size and modification date.

## 4. Check account authentication status

```bash
sudo passwd -S vishal
```

Output:
```text
vishal NP 12/29/2026 0 999 1 -1
```

Displays the password status and password-aging information.

