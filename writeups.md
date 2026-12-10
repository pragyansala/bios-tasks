
# Bandit Level 0

1. Connected to the Bandit server using SSH(secure shell).
2. Used hostname: `bandit.labs.overthewire.org`.
3. Used port: `2220`.
4. Logged in with username `bandit0` and password `bandit0`.
5. After login, moved to Level 1.
6. Used `ls` to find the `readme` file.
7. Used `cat readme` to read the next level's password.
8. Used the password to log in as `bandit1`.

# Bandit Level 1 to Level 2

1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit1`and password `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`.
3. Found a file named `-` in the home directory.
4. Used the command `cat ./-` to read the file.
5. Found the next level's password: `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`.
6. Used this password to log in as `bandit2` using SSH.

# Bandit Level 2 to Level 3

1. connected to the bandit server using SSH.
2. Logged in with username `bandit2` and password  `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`.
3. check the file using `ls -l` command.
4. The password is in the file `--spaces in this filename`.
5. used the cat command `cat --"spaces in this filename`.
6. I found the password `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`
7. used this password to log into `bandit3` using SSH.

# Bandit Level 3 to Level 4

1. connected to the bandit server using SSH.
2. Logged in with username `bandit3` and password `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`.
3. check the directory `inhere`  using  the command `ls -l`.
4. Enter into the directory using `cd inhere`.
5. Now from the question the file is present in the hidden files, so to find the hidden files we use the command `ls -la`.
6. After executing the command we can found a file named `...Hiding-From-You`.
7. In this file the password is present so we executing the command cat `"./...Hiding-From-you"`.
8. I found the password `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`.
9. used this password to log into `bandit4` using SSH.

# Bandit Level 4 to Level 5

1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit4` using the password obtained from level 3
3. Entered the `inhere` directory using `cd inhere`.
4. Used the `ls` command to list the files.
5. Used the `file ./*` command to identify the human-readable file.
6. Found the file containing ASCII text.
7. Used the `cat ./file07` command to read the file and find the password.
8. Used this password `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG` to log bandit `bandit5` using SSH.

# Bandit Level 5 to Level 6

1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit5` and the password obtained from Level 4.
3. Entered the `inhere` directory using the command `cd inhere`.
4. Used the `ls -l` command to explore the directory.
5. Used the `find . -type f -size 1033c ! -executable` command to search for the file matching the given conditions.
6. Found the file that was human-readable, exactly 1033 bytes in size, and not executable.
7. Used the `cat maybehere07/.file02` command to read the file and obtain the password.
8. Used this password to log into `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW` as bandit6 using SSH.



