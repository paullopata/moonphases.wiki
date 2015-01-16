Welcome to the moonphases wiki!

Notes from Paul to begin:
Adding pseudo code to get sunrise and sunset.  Input is local date, local longitude, local latitude.  No error checking built in (all these things might fall  out of scope).  

These calculations come from <\it Practical Astronomy with your Calculator or Spreadsheet> by Duffet-Smith and Zwart (4th ed)

Subroutine (p. 49): 
1. Calculate Sun's position at midday with output coordinates \alpha_{dot} and \delta_{dot} and \beta_{dot}=0 (Not sure if this horizon coordinates, equatorial coordinates, or ecliptic coordinates - I think I can muddle my way through the calculations following the recipes in the book without knowing for now. I think it's the ecliptic.)  
2. Calculate the 