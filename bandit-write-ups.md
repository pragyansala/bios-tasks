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
