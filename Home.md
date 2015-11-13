New start.  Nothing to do with the moon.

Now we're trying to calculate the Jones polynomial of a knot (or link), given its braid description (with trivial closure) and a simple choice of direction of the strings (all going "upward" in the braid and returning with the trivial closures).  

I've got this program working in Mathematica, and I'm now porting the code to java so Zach can run this shit out of it on some fast machines he's got.

As of 9 November, I've got 173 lines of code and I'm about 1/5 of the way through the Mathematica program.

Some things have been slowing me down.  Not having used java before took a bit to get started.  Also, I've had to program in some of the arithmetic functionality I wanted, although most of it is out there somewhere.  It's been a decent exercise.  I also needed a way to print out matrices on the screen.  I've come up with a solution that I'm happy with for all the matrices I'll be working with.  (Consisting of only one's, zeroes, and negative ones.)

Play around with this if you like.  You can change the braid words and see what happens.  

13 November, 1:30 AM DC Time:
Update.  I've got the major pieces of the code ported over.  Seems to work well.  Don't have the Jones polynomial yet, because of the abstract algebra.  The two arrays, loopCountArray and aCountArray have all we need to calculate the Jones polynomial.  Now I've gotta figure out how to determine the coefficients and powers of the polynomial without using symbols.  Hmm....
I'm happy with what I've got so far.  I haven't tested the hell out of it, but since my simple cases work out, and I based it on working code, I'm assuming it works.  Big test will be when we compare our calculated values of the Jones polynomial with known values of the same knot.  Then we can run the hell out of it.
I gotta get some sleep.  
