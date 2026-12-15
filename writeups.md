
# Bandit Level 0

1. Connected to the Bandit server using SSH(secure shell).
2. Used hostname: `bandit.labs.overthewire.org`.
3. Used port: `2220`.
4. Logged in with username `bandit0` and password `bandit0` using the below command.
   ```bash
    ssh -p 2220 bandit0@bandit.labs.overthewire
   ```
6. After login, moved to Level 1.
7. Used `ls` to find the `readme` file.
8. Used `cat readme` to read the next level's password.
9. Used the password to log in as `bandit1`.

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
4. The password is in the file `--spaces in this filename--`.
5. used the cat command `cat "./--spaces in this filename--"`.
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

 # Bandit Level 6 to Level 7
1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit6` and the password obtained from
   Level 5.
3. Used the find command to search the server for a file owned by
   user bandit7, owned by group bandit6, and exactly 33 bytes in
   size.
   ```bash
   find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
   ```
5. Found the file matching all the given conditions.
6. Used the cat command with the file's path to read its contents and
   obtain the password `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3` for the next level.
7. Used this password to log in as `bandit7` through SSH.

# Bandit Level 7 to Level 8
1. connected to the bandit server using SSH.
2. Logged in with username `Bandit7` and the password obtained from level 6.
3. I used `ls -l` to check the file.
4. Used the below command to find the password which is present next to `millionth`.
   ```bash
    cat data.txt|grep millionth*
5. The `cat data.txt` gives it output as input to `grep millionth*` so it founds the password next to millionth.
6. used this password `VR1ljMayciFxbnUokuQmJFw6QC9VKtub` to log in as `bandit8` through SSH.

# Bandit Level 8 to Level 9

1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit8` and the password obtained from Level 7.
3. Used the `ls` command to locate the `data.txt` file.
4. Used the below command to find the line that occurs only once.
 ```bash
   sort data.txt | uniq -u
   ```
6. Found the unique line, which contained the password for the next level.
7. Used this password `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl` to log in as `bandit9` through SSH.

# Bandit Level 9 to Level 10
1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit9` and the password obtained from
   Level 8.
3. Used the `ls` command to locate the `data.txt` file.
4. Used the strings data.txt command to display the human-readable
   text inside the file.
5. Used the grep command to find the line containing several =
   characters
   ```bash
   strings data.txt | grep "==="
   ```
6. Found the line containing the password `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG` for the next level.
7. Used this password to log in as `bandit10` through SSH.

# Bandit Level 10 to Level 11

1. connected to the Bandit server using SSH.
2. Logged in with username `bandit10` and the password obtained from
   Level 9.
3. Used the `ls-l` to check the file `data.txt`.
4. To decode the base64 encoded data present file we have to use base64 command.
   ```bash
    base64 -d data.txt
   ```
5. I found the password `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro` for the next level.
6. Used this password to log in as `bandit11` through SSH.

# Bandit Level 11 to Level 12

1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit11` and the password obtained from Level 10.
3. Used the `cat data.txt` command to view the file contents.
4. Identified that the text was encoded using ROT13.
5. Used the following command to decode the text:

   ```bash
   cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
   ```

6. Obtained the password `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN` for the next level.

## Command Explanation

`cat data.txt` – Reads the contents of the file.
 `tr` – Translates characters.
 `A-Za-z` – Selects all uppercase and lowercase letters.
 `N-ZA-Mn-za-m` – Rotates the letters by 13 positions.
   
# Bandit Level 12 → Level 13

1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit12` and the password obtained from Level 11.
3. Created a temporary directory using `mktemp -d`.
4. Copied `data.txt` into the temporary directory using `cp`.
5. Used `xxd -r data.txt > data` to convert the hexdump into its original binary format.
6. Used `file data` to identify the file format.
7. Found that the file was GZIP compressed and decompressed it using `gzip -d`.
8. Used the `file` command again and identified the next file as a TAR archive.
9. Extracted the TAR archive using `tar -xf`.
10. Repeated the process of identifying and extracting the compressed files until reaching a readable text file.
11. Used the `cat` command to display the password for Level 13.

### Commands Used

```bash
mktemp -d
cd /tmp/file
cp data.txt /tmp/file
xxd -r data.txt > data
file data
mv data data.gz
gzip -d data.gz
file data
tar -xf data
ls -l
file *
```
# Bandit Level 13 to Level 14

1. Connected to the Bandit server and logged in as `bandit13`.
2. Used `ls -la` to list the files in the home directory.
3. Found the private SSH key named `sshkey.private`.
4. Exited the Bandit 13 SSH session using:
   ```bash
      exit
   ```
5. From the local computer, copied the private key from the Bandit
   server using SCP:
   ```bash
   scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private
   ```
7. Changed the private key's permissions so that only the file owner
   can read and write it:
   ```bash
   chmod 600 sshkey.private
   ```
9. Used the private key to log in directly as bandit14:
    ```bash
   ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
    ```
11. After logging in as bandit14, read the password for the next
   level `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`

# Bandit Level 14 to  Level 15
1. Connected to the Bandit server using SSH.
2. Logged in with username `bandit14` and the password obtained from Level 13.
3. Used the nc command to connect to port 30000 on localhost.
 ```bash
nc localhost 30000
 ```
5. Submitted the current level password to the server.
6. Received the password for Level 15 is `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`.

# Bandit Level 15 to Level 16

1. Connected to the Bandit server using SSH.
2. Logged in as `bandit15` using the previous level's password.
3. Used the following command to establish an encrypted connection:
  ```bash
   openssl s_client -connect localhost:30001 -quiet
  ```
4. Entered the current level password into the connection.
5. Received the password for Bandit Level 16 is `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`.

# Bandit Level 16 to Level 17

1. Scanned ports 31000–32000 using `nmap -sV localhost -p 31000-32000`.
2. Identified the open ports.
3. Used `openssl s_client -connect localhost:PORT -quiet` to establish SSL/TLS connections.
4. Entered the Level 16 password into the correct service.
5. Retrieved the SSH private key from the server.
6. Saved the private key in a file `bandit17.key`.
7. Changed permissions using `chmod 600 /tmp/bandit17.key`.
8. Connected to Level 17 using SSH with the private key by using the command
   ```bash
    ssh -i /tmp/bandit17.key bandit17@bandit.labs.overthewire.org -p 2220`
   ```
10. we found the password by using the command:
     ```bash
    cat /etc/bandit_pass/bandit17`.
     ```
12. Recieved the password for level 17 is `pWXMAZoxGC8JmDMfmT5MGEsobMM3vnj2`

# Bandit Level 17 to Level 18

1. Used `ls` to list the files in the home directory.
2. Found two files: `passwords.old` and `passwords.new`.
3. Used `diff ` command to compare both files.
   ```bash
   diff passwords.old passwords.new
   ```
5. The output showed that line 42 was different.
6. `<` represented the old line, and `>` represented the new line.
7. Identified the changed line using the `>` symbol.
8. The changed line in `passwords.new` contained the Level 18 password.
10. Recieved the  password for level 18 is `OQxXZjELndr90zuhOTDYBEomI0SZITXI`.

# Bandit Level 18 → Level 19

1. The Level 19 password is stored in a file named `readme`.
2. The `.bashrc` file is modified to log us out whenever we connect through SSH.
3. Instead of logging in normally, we execute a command directly through SSH.
4. Used the following command:
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```
5. Entered the Level 18 password after executing the command.
6. The `cat readme` command displayed the contents of the file.
7. The output contained the password `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI` for Level 19.

# Bandit Level 19 → Level 20

1. Used `ls -l` to list the files and check their permissions.
2. Found an executable named `bandit20-do` in the home directory.
3. Executed it using `./bandit20-do` to understand how it works.
4. The binary has SUID permission, which allows it to run with its owner's permissions.
5. Used the binary to read the Level 20 password:
   ```bash
   ./bandit20-do cat /etc/bandit_pass/bandit20
   ```
7. The command displayed the password `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA` for Level 20.


# Bandit Level 20 → Level 21

1. Login to Bandit Level 20.
2. List the files using `ls` command.
3. Open another terminal and start a Netcat listener:
   ```bash
   nc -l -p 1234
   ```
   4. In the first terminal, execute:
  ```bash
   ./suconnect 1234
   ```
5. In the Netcat terminal, enter the Level 20 password and press Enter.
6. The program verifies the password and returns the Level 21 password.

## Commands Used

- `ls` – Lists files.
- `nc -l -p 1234` – Starts a listener on port 1234.
- `./suconnect 1234` – Connects to the specified port.



