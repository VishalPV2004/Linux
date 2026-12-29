# Linux Output Filtering

## 1. Limit output using head

Displays the first 10 lines by default.

```bash
who | head -n 10
w | head -n 10
last | head -n 10
```

## 2. Limit output using tail

Displays the last 10 lines by default.

```bash
last | tail -n 10
```

## 3. Sort command output

```bash
last | sort -k6
```

Sorts the output based on the sixth field.

## 4. Incorrect commands and corrections

| Incorrect command | Correct command |
|---|---|
| `who \| LIMIT 19` | `who \| head -n 19` |
| `who head 10` | `who \| head -n 10` |
| `who \| head 10` | `who \| head -n 10` |

## 5. Important syntax

```bash
command | head -n 10
```

- `|` passes the output of one command to another.
- `head` displays the beginning of the output.
- `-n 10` limits the output to 10 lines.
- `tail` displays the end of the output.