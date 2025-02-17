For rsmangler - used flags “l, p, e, i, a , u, s”
-l = lowercase the word,
-p = permutate all the words,
-e = add ed to end of words,
-i = add ing to end of word,
-a = create acronym,
-u = uppercase the word,
-s = swap the case of the word

If you cannot nslookup an IP, we can use the DNS server to get its name. "nslookup 10.0.5.21 10.0.5.22"

Cewl will allow us to make wordlists. In this lab I used it against each users page. 

![image](https://github.com/user-attachments/assets/1d970bdc-e9fb-4200-89af-5dfde44e5794)


After running rsmangler against the created user text files, new passwords were appended to the original files.

![image](https://github.com/user-attachments/assets/925921f7-55ad-4b57-a147-d564bbdb6c1c)


Turning off recursion with dirb will show pages on a website. This is how we are able to see the /admin page.

![image](https://github.com/user-attachments/assets/8fda9306-b1cc-46d1-9086-70c51bac8ec1)

# Hydra

`hydra -l (username) -P (password file) -s 80 -f 10.0.5.21 http-get /admin/`

This will bypass authentication and guess passwords. For the admin welcome page, I was able to use samwise's info.

![image](https://github.com/user-attachments/assets/4b2cc9a0-b264-4276-a039-5028cff48b43)

Brute forcing with hydra will take some time:

![image](https://github.com/user-attachments/assets/1bbc445c-7e05-42d5-b526-0647834f7d41)

