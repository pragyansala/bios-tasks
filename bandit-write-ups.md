# Bandit Level 0

## Level Goal

The goal of this level is to connect to the Bandit game server using SSH.

We need the following details to connect:

- **Host:** bandit.labs.overthewire.org
- **Port:** 2220
- **Username:** bandit0
- **Password:** bandit0

## Command Used

```bash
ssh
```

## Solution

**Step 1:** Open the terminal in Linux or Kali Linux.

**Step 2:** Use the SSH command to connect to the Bandit server.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

**Step 3:** When prompted for the password, enter:

```text
bandit0
```

**Step 4:** After successful authentication, we will enter the Bandit Level 0 remote system.

## Command Explanation

- `ssh` – Used to connect securely to a remote computer.
- `bandit0` – Username of the account.
- `bandit.labs.overthewire.org` – Address of the remote server.
- `-p 2220` – Specifies the port number used for the connection.

## What I Learned

- What SSH (Secure Shell) is.
- How to connect to a remote Linux server.
- How to specify a username, hostname and port number.
- How to log in to a remote system using a terminal.

## Reference

[OverTheWire Bandit](https://overthewire.org/wargames/bandit/)

# Bandit Level 9 → Level 10

## Challenge Description

The password for the next level is stored in the file `data.txt`, inside one of the few human-readable strings, preceded by several `=` characters.

**Website:** [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)

## Commands Used

- `strings` – Extracts human-readable strings from a file.
- `grep` – Searches for lines matching a particular pattern.

## Solution

1. First, I used the `strings` command to extract readable text from `data.txt`.
2. Then, I used `grep` to filter the output and find lines containing multiple `=` characters.
3. The matching line contains the password for the next level.

## Command

```bash
strings data.txt | grep "==="
```

## What I Learned

- How to extract readable strings from binary or non-text files.
- How to search for specific patterns using `grep`.
- How to combine commands using a pipe (`|`).

> **Key Concept:** The pipe operator sends the output of one command as the input of another command.

## Reference

[OverTheWire Bandit](https://overthewire.org/wargames/bandit/)

