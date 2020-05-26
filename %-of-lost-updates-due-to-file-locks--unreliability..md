- On Windows file lock completely reliable – no race conditions. 

- On Mac file lock are not completely reliable.
Following table displays how percentage of lost updates increasing with increase of  
number of processes accessing cache simultaneously. 

200 updates were executed in each case. 

Key Chain is used as underlying persistence mechanism. 

Number of processes accessing cache simultaneously | % of lost updates
-----| ------- |
5 | 0
7 | 2
10 | 2
15 | 2
20 | 2
25 | 2
30 | 5 