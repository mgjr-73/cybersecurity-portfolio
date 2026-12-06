# Day 1 - Who's Home?

### Concepts Covered and Activities:
- How operating systems keep track of user accounts. 
- The difference between standard user and administrator accounts.
- Review existing accounts in Windows Local Users, Groups and Event Viewer under Computer Management.
- A lab (Task 6) to find a suspicious account by searching for EventIDs 4720 (New User Account Created) and 4624 (Account Successfully Logged In) and disable it.

### Task 6 - Uninvited Guest
1. Examine users and group associations on the endpoint.

   <img src="./images/thm-aoc-d1-01.png" />
   <img src="./images/thm-aoc-d1-02.png" />

2. In the Event Viewer, filter for 4720, and take note of each new account created, INCLUDING the Subject account that created it. There should be only three.

   <img src="./images/thm-aoc-d1-03.png" />

3. Change the filter keyword to 4624. You are given a time window for login activity so focus on that time span. You should be able to identify three accounts.  

4. Examine the posts on the Notice Board. You should be able to deduce which users are legitmate so you can rule them out of the new users you noted earlier in (2) and (3).

   <img src="./images/thm-aoc-d1-04.png" />

   Clues for your notes:
   - Somebody just joined the team.
   - Something routine happens in the wee hours.
   - Who seems to be in charge of IT?  

   

5. Examine the emails. Two of them can confirm the legitimacy of the account users that logged in the night before, so you can rule them out. The clues from (4) can be handy here.

   <img src="./images/thm-aoc-d1-05.png" />

6. At this point, you should be left with one user account that does not have an alibi. The flag will be revealed once you disable the suspicious account...

   <img src="./images/thm-aoc-d1-06.png" />