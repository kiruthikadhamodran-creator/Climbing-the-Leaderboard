Algorithm
Remove duplicate scores from the leaderboard.
Keep only unique scores in sorted order.
For each player score:
Compare it against the unique leaderboard scores.
Find its position.
Calculate the rank using dense ranking rules.
Store and return all ranks.
Example

Input

7
100 100 50 40 40 20 10
4
5 25 50 120

Output

6
4
2
1
Explanation

Unique leaderboard scores:

100, 50, 40, 20, 10

Player scores:

5 → Rank 6
25 → Rank 4
50 → Rank 2
120 → Rank 1
Time Complexity
O(n + m) where:
n = number of leaderboard scores
m = number of player scores
Space Complexity
O(n) for storing unique leaderboard scores.
