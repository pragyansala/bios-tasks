###1)Bandit Level 0 – Writeup

**challange:** Log in to the Bandit game server using SSH.

**Steps:**

1. Open the terminal.
2. Connect to the server using the following command:

   ```bash
   ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```

3. Enter the password:

   ```text
   bandit0
   ```

4. now we can logged into the Bandit server.
   '''




###2)Bandit Level 0 → Level 1 – Writeup

**challange:** Find the password for Level 1.

**Steps:**

1. Logged in as `bandit0`.
2. Used the `ls` command to list the files in the home directory.
3. Found a file named `readme`.
4. Used the `cat` command to read the file:

   ```bash
   cat readme
   ```

5. Found the password for the next level.

**Password:**
```text
6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```

6. Used the password to log in as `bandit1`

   ```bash
   ssh bandit1@bandit.labs.overthewire.org -p 2220
   ```
