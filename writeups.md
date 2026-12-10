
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
  
    

