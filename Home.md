Welcome to the Ex3_Directed_Graph_Algo wiki!
Here we're going to compare the run time for the algorithms of this task and Ex2 task.
This task developed on Python , while Ex2 task was developed on Java.



|Java/Python|Load               |Save                 |Shortest Path        |TSP           |Center     |
|-----------|-------------------|---------------------|---------------------|--------------|-----------|
|G1         |3MS/2MS            |3MS/2MS              |50MS/4MS             |160MS/238MS   |55MS/15MS  |
|G2         |5MS/5MS            |3MS/2MS              |50MS/4MS             |800MS/267MS   |55MS/50MS  |
|G3         |6MS/6MS            |7MS/6MS              |51MS/4MS             |8SEC32MS/618MS|58MS /230MS|
|G1000      |48MS/45MS          |142MS/140MS          |346MS/64MS           |-/1MIN3SEC    |-/9MIN23SEC|
|G10000     |540MS/530MS        |1SEC267MS/1SEC200MS  |1sec903MS/650MS      |-/-           |-/-        |
|G100000    |16SEC90MS/15SEC63MS|35SEC200MS/30SEC600MS|16sec709MS/19SEC200MS|Null          |Null       |

G1:
Center: Java - 55 MS , Python - 15 MS.

Shortest Path: Java - 50 MS , Python - 4 MS.

TSP: Java - 160 MS , Python - 238 MS.

Load: Java - 3 MS , Python - 2 MS.

Save: Java - 3 MS , Python - 2 MS.


G2:

Center: Java - 55 MS , Python - 50 MS.

Shortest Path: Java - 50 MS , Python - 4 MS.

TSP: Java - 800 MS , Python - 267 MS.

Load: Java - 5 MS , Python - 5 MS.

Save: Java - 3 MS , Python - 2 MS.


G3:

Center: Java - 58 MS , Python - 230 MS.

Shortest Path: Java - 51 MS , Python - 4 MS.

TSP: Java - 8 SEC 32 MS MS , Python - 618 MS.

Load: Java - 6 MS , Python - 6 MS.

Save: Java - 7 MS , Python - 6 MS.


G1000:

Center: Java - Null , Python - 9 MIN 23 SEC.

Shortest Path: Java - 346 MS , Python - 64 MS.

TSP: Java - Null , Python - 1 MIN 3 SEC.

Load: Java - 48 MS , Python - 45 MS.

Save: Java - 142 MS , Python - 140 MS.


G10000:

Center: Java - Null , Python - Null.

Shortest Path: Java - 1 sec 903 MS , Python - 650 MS.

TSP: Java - Null , Python - Null.

Load: Java - 540 MS , Python - 530 MS.

Save: Java - 1 SEC 267 MS , Python - 1 SEC 200 MS.


G100000:

Center: Java - Null , Python - Null.

Shortest Path: Java - 16 sec 709 MS , Python - 19 SEC 200 MS.

TSP: Java - Null , Python - Null.

Load: Java - 16 SEC 90 MS , Python - 15 SEC 63 MS.

Save: Java - 35 SEC 200 MS , Python - 30 SEC 600 MS.

