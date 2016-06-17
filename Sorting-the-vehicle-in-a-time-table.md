# Sorting the vehicle in a time table

Time tables are tables for visualizing the passage times of vehicles at the stop points. For example:

|stop|  A  |  B  |  C  |
|----|-----|-----|-----|
|  1 |10:00|11:00|13:00|
|  2 |10:30|11:30|13:37|
|  3 |11:00|12:00|14:00|

In this example, there are 3 vehicles A, B and C that stop to the stop points 1, 2 and 3.

Generating time tables is not a trivial problem. For example, these two time tables are valid:

|stop|  C  |  A  |  B  |
|----|-----|-----|-----|
|  1 |     |01:00|02:00|
|  2 |     |02:00|03:00|
|  3 |     |03:00|04:00|
|  4 |     |05:00|     |
|  5 |     |07:00|     |
|  6 |08:00|09:00|07:00|
|  7 |09:00|10:00|     |
|  8 |10:00|11:00|     |

|stop|  A  |  B  |  C  |
|----|-----|-----|-----|
|  1 |01:00|02:00|     |
|  2 |02:00|03:00|     |
|  3 |03:00|04:00|     |
|  4 |05:00|     |     |
|  5 |07:00|     |     |
|  6 |09:00|07:00|08:00|
|  7 |10:00|     |09:00|
|  8 |11:00|     |10:00|


