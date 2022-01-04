## Concepts
For this project, students are expected to look at this concept:
* [SDL2 - Installation]()
## Background Context
This project is NOT mandatory at all. It is 100% optional. Doing any part of this project will add a project grade of over 100% to your average. Your score won’t get hurt if you don’t do it, but if your current average is greater than your score on this project, your average might go down. Have fun!

Be careful with tutorials/help online: We are using `SDL2`, and not `SDL-1.2`!

## Resources
### Read or watch:
* Install SDL2 concept page
* [SDL2 tutorials](http://lazyfoo.net/tutorials/SDL/index.php)
## Requirements
### General
* The OS of your choice
* A README.md file, at the root of the folder of the project is mandatory
* All your functions must be commented and respect the Betty style
* Your functions should be maximum 60 lines long (one statement per line)
* Your functions should be maximum 80 column long
* No more than 5 functions per file
* There is no forbidden function for this project. You are allowed to use any system call and/or standard library function.
* You are allowed to use [all the functions provided by SDL2](https://wiki.libsdl.org/CategoryAPI)
## More Info
### Manual QA Review
It is your responsibility to request a review for this project from a peer before the project’s deadline. If no peers have been reviewed, you should request a review from a TA or staff member.
***
### Tasks
## 0. Basics
> #advanced
### Isometric projection
The following image is the isometric projection of a grid:

![asd](https://holbertonintranet.s3.amazonaws.com/uploads/medias/2020/9/10a0e33273cfd07850f6d91ead6bce73dfc6b32b.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIARDDGGGOU5BHMTQX4%2F20220104%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220104T030803Z&X-Amz-Expires=86400&X-Amz-SignedHeaders=host&X-Amz-Signature=64416a5935a23f7e4f4a7b21e0f7ea39a34dfd7c567969ca175042443f3549e9)
Given the following altitudes,

```
120 60 40 60 20 -20 -80 -120
40 20 30 30 -10 -40 -90 -110
20 30 10 06 -6 -20 -26 -90
00 -6 10 10 -6 -20 -20 -40
-20 -20 -18 -14 -40 -20 -20 -30
-10 -10 -10 -10 -8 -20 -20 -30
20 10 10 10 10 04 10 -10
30 24 24 22 20 18 14 16
```
the grid should look like this:
![asd](https://holbertonintranet.s3.amazonaws.com/uploads/medias/2020/9/a7111e7e11bd23c0b66e79f97f32d879e89dcff5.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIARDDGGGOU5BHMTQX4%2F20220104%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220104T030803Z&X-Amz-Expires=86400&X-Amz-SignedHeaders=host&X-Amz-Signature=02a925501e68fe46411f6f9010fdb271076f9a0b0076ddc0cd7be7e04f5f2ae3)
### Maths
To draw a grid using isometric projection, you’ll need to convert 3D coordinates (coordinates in the real world) to 2D coordinates (coordinates on the screen), as follows:
![asd](https://holbertonintranet.s3.amazonaws.com/uploads/medias/2020/9/e07c3b1a34523b467eec5235b646194617354b42.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIARDDGGGOU5BHMTQX4%2F20220104%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220104T030803Z&X-Amz-Expires=86400&X-Amz-SignedHeaders=host&X-Amz-Signature=d319f5fdf9937076b5e2cc478a9d2c2062deeca862941ddcaf09e5145416c6eb)

You can choose to incline your grid as much as you want.
```
WX = inclination * X - inclination * Y;
WY = (1 - inclination) * X + (1 - inclination) * Y - Z;
```
where an `inclination` of 70% would have a value of `0.7` in this above equation.
### Requirements
* Usage: `terrain file`
* Draw a grid using an isometric projection
* The grid must be described in a file (see above example)
* The color used to draw the grid doesn’t matter (same for the background)
* The grid doesn’t need to be exactly the same as the one shown above. But make sure you have a coherent isometric projection.
* Your grid must be centered and takes as much space as possible on the screen. We should be able to see the whole screen.
* Your program should end when the user is pressing the `ESC` key
## Repo:
* GitHub repository: Raise_the_terrain