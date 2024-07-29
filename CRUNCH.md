# What is Crunch tool?
Crunch is a wordlist generating tool that comes pre-installed with Kali Linux. It is used to generate custom keywords based on wordlists. It generates a wordlist with permutation and combination. We could use some specific patterns and symbols to generate a wordlist.

STEP 1 : To install crunch tool use the following command : apt install crunch.

STEP 2 : To check the installation. Use - crunch -h .

STEP 3 : To save the wordlist to a file with -o option.

Use : crunch  1 2 0123456789 -o wordlist.txt - This command will generate a wordlist of 110 words having the one and 2 digit numbers with all combinations of digits 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 and will copy the same to a text file named as wordlist.txt.
![image](https://github.com/user-attachments/assets/d3b963a1-6b29-4906-9a92-f5c95829a7d6)
![image](https://github.com/user-attachments/assets/86c3ae1a-d837-4f61-adb4-8eddfe612a06)
STEP 4 : To create a word list of specific numbers.

Use : crunch 1 2 0123456789 - This command will generate a wordlist of 110 words having the one and 2 digit numbers with all combinations of digits 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. you could use alphabets .
![image](https://github.com/user-attachments/assets/62fddd53-1265-407a-a627-fcddb2202499)
