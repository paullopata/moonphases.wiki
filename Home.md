Notes from Paul to begin:
Adding pseudo code to get sunrise and sunset.  Input is local date, local longitude, local latitude.  No error checking built in (all these things might fall  out of scope).  

These calculations come from <\it Practical Astronomy with your Calculator or Spreadsheet> by Duffet-Smith and Zwart (4th ed)

Subroutine (p. 112): 
1. Calculate Sun's position at midday with output equatorial coordinates \alpha_{dot} and \delta_{dot} (Note that in this coordinate system the sun is at \beta_{dot}=0.  The \alpha_{\dot} is referred to as right ascension and \delta_{dot} is referred to as declination.)   
2. Calculate the corresponding rising and setting times in Universal Time (at Greenwich, England and at the date of Greenwich).  Output UniversalTime_{rising} and UniversalTime_{setting}
3. Convert universal time to local civil time with outputs LocalCivilTime_{rise} and LocalCivilTime_{set}

