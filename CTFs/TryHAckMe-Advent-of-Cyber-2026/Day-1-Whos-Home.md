## Day 1 covered:
- How operating systems keep track of user accounts. 
- The difference between standard user and administrator accounts.
- Review existing accounts in Windows Local Users, Groups and Event Viewer under Computer Management.
- A lab (Task 6) to find a suspicious account by searching for EventIDs 4720 (New User Account Created) and 4624 (Account Successfully Logged In) and disable it.

## Task 6 - Uninvited Guest
In order to adhere to the CTF guidelines, I will not share answers and reveal screenshots that give them away. Instead, I will share the steps I took to get the flag(s) 
- Examine users and group associations on the endpoint.
   <img src="./images/thm-aoc-d1-01.png" />
   <img src="./images/thm-aoc-d1-02.png" />
- In the Event Viewer, filter for 4720, and take note of each new account created, INCLUDING the Subject account that create it. There should be only three.
   <img src="./images/thm-aoc-d1-03.png" />
- Change the filter keyword to 4624. You are given a time window for login activity so focus on that time span. you should be able to identify three accounts.
- Examine the posts on the Notice Board. You should be able to deduce which users are legitmate so you can rule them out of the new users you noted earlier.
   <img src="./images/thm-aoc-d1-04.png" />
- Examine the emails. Two of them can confirm the legitimacy of the account users that logged in the night before, so you can rule them out.
   <img src="./images/thm-aoc-d1-05.png" />
- At this point, you should be left with one user account that does not have an alibi. The flag will be revealed once you disable the suspicious account.
   <img src="./images/thm-aoc-d1-06.png" />