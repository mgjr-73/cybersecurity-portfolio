### Concepts Covered and Activities:
- Weak passwords can be cracked by attackers with minimal effort.
- Attackers obtain passwords using **Brute Force** and **Dictionary** attacks, or reuse stolen passwords in **Credential Stuffing** attack.
- Best practices to create strong passwords by implementing methods such as:
    - length (minimum of 16 characters) 
    - complexity (mix of upper and lower case letters, numbers, and special characters)
    - uniqueness (do not use the same password across accounts)
- Solve managing multiple passwords for multiple accounts by using a password manager.
- Use Multi-Factor Authentication (MFA) for an added layer of security.
- A game (Task 5) with three levels. 

   <img src="./images/thm-aoc-d2-01.png" />

   In each level you must determine whether or not the set of sample passwords would survive a password attack. 

   <img src="./images/thm-aoc-d2-02.png" />

   Answer most of them correctly to obtain the flags. 

   The games are fairly easy to solve as long as you understand the learning material.

   The games walk through how attackers exploit weak passwords utilizing methods in order of complexity, with the top being the fastest:
   
    1. Using a list of common/famous passwords as a tool argument or manually if working with a short list.
    2. Using a dictionary file as a tool argument.
    3. Using a combination of words and numbers that humans tend to use because it's easier to remember. The attacker typically does some reconnaissance on the target to come up with possible combinations.
    4. Using letter or symbol swap (l33tspeak).
    5. Try every combination. Last resort.


