# Task 3 – Check Access Rights

## 1. Check the current username

```bash
whoami
```

Output:
```text
Kine
```

Displays the currently logged-in username.

## 2. Display the HOME environment variable

```bash
echo $HOME
```

Output:
```text
/home/Kine
```

Displays the home directory of the current user.

## 3. Display the SHELL environment variable

```bash
echo $SHELL
```

Output:
```text
/bin/bash
```

Displays the default login shell.

## 4. Display user and group IDs

```bash
id
```

Output:
```text
uid=1002(Kine) gid=27(sudo) groups=27(sudo),1000(vboxuser)
```

Displays the current user's UID, primary GID and supplementary group memberships.