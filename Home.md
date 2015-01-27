Notes from Paul to begin - this page looks like crap but I'm more interested in getting my thoughts down tonight and clean up later:

Adding pseudo code to get sunrise and sunset.  Input is local date, local longitude, local latitude.  No error checking built in (all these things might fall  out of scope).  

These calculations come from *Practical Astronomy with your Calculator or Spreadsheet* by Duffet-Smith and Zwart (4th ed)

Routine (p. 112):   
1. Calculate Sun's position at midday with output equatorial coordinates \alpha_{dot} and \delta_{dot} (Note that in this coordinate system the sun is at \beta_{dot}=0.  The \alpha_{\dot} is referred to as right ascension and \delta_{dot} is referred to as declination.)     
2. Calculate the corresponding rising and setting times in Universal Time.
3. Convert Universal Time to LocalCivilTime_{rise} and LocalCivilTime_{set}  

Define: Latitude (between 0 and 2\Pi radians)  
Define: Longitude  (between 0 and 1/2 * \Pi radians)  
Define: Local date: Date_year, Date_month, Date_day (note that this may be different from date at Greenwich England)   
Define: Local Timezone Offset (can be determined from Latitude & Longitude, but for now we'll take it as an input)

Subroutine 1 (determine \alpha_{dot}, \delta_{dot} )  
1.0 Convert local date into Greenwich date  
1.1 Find number of days since January 0.0 at the beginning of the year (January 0.0 means at midnight between 30 December and 31 December the previous year!).  Do this by using a lookup table with months and number of days to the beginning of the month, after determining leap/ordinary year (divisible by 4, unless divisible by 100 and-not 400).    
1.2 Add 65 days for every year since 2010 plus 1 extra day for every leap year.  The result is D.  (Note that D can be negative for years earlier than 2010.  For some reason a sun coordinate at January 0.0 2010 is being used a reference point?  This calculation will get less accurate away from this point -  and it's pretty rough anyway.)  Result is D  
1.3 Calculate N = 360*D / 365.242191.  Subtract (or add) multiples of 360 until N lies in the range 0 to 360.  
1.4 Find M_{dot} = N + \epsilon_g - \bar \omega_g (here the values of \epsilon_g = 279.557208 degrees and \bar \omega_g = 283.112438 degrees are found in Table 7 of our reference and are valid at and near our "epoch" date of 0.0 January 2010.)  
1.5 Find E_c = ( 360 / \pi ) * e \sin M_\{dot} (where \pi is 3.1415927 and e = 0.016705 refers to the eccentricity of the sun's orbit on 0.0 January 2010 and is from Table 7 of the reference. Note that the reference gives formulas on page 103 for calculating \epsilon_g, \bar \omega_g, and e on a given date - this will increase the accuracy of the calculation but we don't need it now.)  
1.6 Find \lambda_{dot} = N + E_c + \epsilon_g.  If the result is more than 360 degrees then subtract 360.  This gives the sun's geocentric ecliptic longitude.  (Whatever that means.)  
1.7 Calculate right ascension \alpha_{dot} and declination \delta_{dot} (using \beta_{dot) = 0) (this little 1.7 subroutine can be found on p.53)     
1.7.1  \delta_{dot} =\arcsin{ \sin{\epsilon_g} * \sin{\lambda_{dot} } }  
1.7.2  y = \sin{\lambda_{dot}} * \cos{\epsilon_g}  
1.7.3  x = \cos{\lambda_{dot}}  
1.7.4  \alpha' = \arctan{ y / x}
1.7.5  \alpha_{dot} = \alpha' corrected to lie in correct quadrant where y/x would lie (due to ambiguity of the arctan function)
1.7.6 Convert \alpha_{dot} to hours and minutes and seconds from hours and decimal hours (p. 15 for algorithm)
1.7.7 Convert \delta_{dot} to degrees and minutes and seconds from degrees and decimal degrees (p.39 for algorithm) [NOTE: I think 1.7.6 and 1.7.7 aren't necessary since next subroutine uses the other format for their values.]

SubRoutine 2 (start on p. 69)
2.1 Using \phi = Lattitude, \cos{H} = - (sin{\nu} + \sin{\phi} * \sin{\delta}) / (\cos{\phi} * \cos{\delta})
2.2 If \cos{H} < -1 |or| \cos{H} > 1, Return ERROR (Note: We'll have to deal with this error in a way that makes sense for our graphic - this means the sun never crosses the horizon that day)
2.3 H = \arccos{\cos{H}}.
2.4 Find Local Sidereal Time of rising, LST_r = \alpha_{dot}  - H mod 24 (in case it falls out of the range of 0 to 24 hours)
2.5 Find Local Sidereal Time of setting, LST_s = \alpha_{dot}  + H mod 24 (in case it falls out of the range of 0 to 24 hours)
2.6 Find the azimuth (coordinate) for rising, A_r = \arccos{ (sin{\delta} + \sin{\nu} * \sin{\phi}) / (\cos{\nu} * \cos{\phi}) } and restore the range of 0 to 360 (?)
2.7 Find azimuth for setting, A_z = 360 - A_r.  (Does this break down for sun since we're moving with respect to it?)
2.8 Convert Local Sidereal Time , LST, to Greenwich Sidereal Time using GST = LST - ( Longitude / 15 ).
2.9 Find Greenwich calendar date from local date/time (incomplete)
2.10 
2.9 Convert Universal times to local times // UNFINISHED


Subroutine[JulianDayFromCalendarDate] //Note that INT means to take the integer part of a number  
Input:  
  Int GreenwichCalendarDate_year    
  Int GreenwichCalendarDate_month    
  Int GreenwichCalendarDate_day     
Output:  
  Int JulianDay    
1. Set y= GreenwichCalendarDate_year    
2. Set m = GreenwichCalendarDate_month    
3. Set d = GreenwichCalendarDate_day    
4. If m= 1 or 2, set y' = y-1 and m' = m+12  
  else y'=y, m' = m  
5. If(y>1582 OR (y=1582 AND m>10) OR (y=1582 AND m=10 AND m>=15), B = 2 - INT(y'/100)+ INT( INT(y'/100) / 4)
  else B=0)  
6. IF( y' < 0, C = INT(365.25 * y' - 0.75), else C = INT(365.25 * y')  
7. D = INT( 30.6001*(m'+1) )  
8. JulianDay  = B + C + D + d + 1720994.5  
end Subroutine  
 
Subroutine[GreenwhichDatefromLocalDateAndTime]
Input:
  Int LocalCalendarDate_year
  Int LocalCalendarDate_month
  Int LocalCalendarDate_day
  Int LocalTimeOffset //timezone information - range from -12 to +11
  Int LocalHour //(within range of 0 <= LocalHour < 24)
  Int LocalMinute //(within range of 0 - 59)
  Int DaylightSavings  //(1 for Daylight Savings time, 0 for standard time)

Output:
  Int GreenwichCalendarDate_year
  Int GreenwichCalendarDate_month
  Int GreenwichCalendarDate_day

1. LocalTime = LocalHour+LocalMinut/60 //Change to decimal time
2. ZoneTime = LocalTime - DaylightSavings
3. UT = [ ZoneTime - LocalTimeOffset ] Mod 24 // Subtract time zone offset to get UT (Greenwich time)
4. If ( UT = ZoneTime - LocalTimeOffset, GreenwichCalendarDate 

Subroutine[DayOfYear]
Input:
  Int LocalCalendarDate_year
  Int LocalCalendarDate_month
  Int LocalCalendarDate_day
Output:
  Int DayOfYear

If( LocalCalendarDate_year

M = LocalCalendarDate_month
D = LocalCalendarDate_day
Y = LocalCalendarDate_year


If ( Y/400 - Int(Y/400) = 0, Leap=1, 
Else( 
  If (Y/4 - Int (Y/4) = 0 AND (NOT (Y/100 - Int(Y/4) = 0 )), Leap = 1,
  Else (Leap = 0)
)  

If(M = 1, DayOfYear = D)
If(M = 2, DayOfYear = 31+D)
If(M = 3, DayOfYear = 59+D+Leap)
If(M = 4, DayOfYear = 90+D+Leap)  
If(M = 5, DayOfYear = 120+D+Leap)  
If(M = 6, DayOfYear = 151+D+Leap)  
If(M = 7, DayOfYear = 181+D+Leap)  
If(M = 8, DayOfYear = 212+D+Leap)  
If(M = 9, DayOfYear = 243+D+Leap)  
If(M = 10, DayOfYear = 273+D+Leap)  
If(M = 11, DayOfYear = 304+D+Leap)  
If(M = 12, DayOfYear = 334+D+Leap)
Return DayOfYear
end Subroutine
 

Table 1: Ordinary Year   
Jan 0  
Feb 31  
Mar 59  
Apr 90  
May 120   
Jun 151  
Jul 181  
Aug 212  
Sep 243  
Oct 273  
Nov 304  
Dec 334  
  
Table 2: Leap Year  
Jan 0  
Feb 31  
Mar 59+1  
Apr 90+1  
May 120+1  
Jun 151+1  
Jul 181+1  
Aug 212+1  
Sep 243+1  
Oct 273+1  
Nov 304+1  
Dec 334+1  