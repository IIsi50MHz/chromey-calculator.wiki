

# Quick Tips #
  * Use up/down arrow keys to access input history.
  * Click on any result to insert it into the input area.
  * Ctrl+Click on any result to copy to clipboard.
  * Click the little arrow at the upper right to pop out to new window.
  * Last result can be accessed using the "@" variable.
  * Create your own user variables -- @abc\_123 = 42
  * Store an unevaluated expression -- @x := 10 meters
  * You'll see a faint "G" next to results caclulated by Google. Click the "G" to see the original Google result.

# Entering expressions #
## Basic examples ##
Many calculations are handled by Cloudy Calculator itself.
  * 2+2
  * 2`*`4
  * 100 - (1+2+5+7+11)`*`2.71828
  * 2 mi + 4 km + 3 lightyears in feet
  * 1/4 cup in tablespoons
  * cos(pi/2)
  * sin(60 degrees)
  * log(123)
  * ln(123)

## Google Calculator examples ##
When Cloudy Calculator can't do the job, Google Calculator handles the calculation.
  * 56 dollars in euros
  * 4 + 0xAF + 0o71 + 0b10 in hex
  * How old is Barack Obama?
  * Population of Seattle

Google Guide maintains an excellent list with many more examples: [Google Calculator (Cheat Sheet)](http://www.googleguide.com/help/calculator.html)

## Wolfram|Alpha examples ##
NOTE: Wolfram asked us to stop sending queries to them. (See comments for [issue 135](https://github.com/IIsi50MHz/chromey-calculator/issues/135) for details.)

~~If neither Cloudy Calculator nor Google Calculator comes up with a result, the expression will get sent on to Wolfram|Alpha. Wolfram|Alpha can handle things like derivative, integrals, equation solving, and vector arithmetic.~~

  * ~~d x^2 / dx~~
  * ~~integral x^2 dx~~
  * ~~solve(2 x^2 - 1 = 0)~~
  * ~~{1,2,3}.{1,2,3}~~
  * ~~{1,2,3}x{1,2,3}~~

~~Wolfram|Alpha maintains a huge list of examples: [Wolfram|Alpha Examples](http://www.wolframalpha.com/examples/) (NOTE: Many, but not all Wolfram|Alpha queries are supported.)~~

___
Comment by project member [bwrobinett](https://code.google.com/u/104675968477008425363/), Apr 18, 2010
> Feel free to flesh this out, re-order things, add new material, add screen shots. Whatever you like.

___
Comment by [franck.corniquet](https://code.google.com/u/103780674655065207493/), Jan 19, 2011
> is it possible to precise the number of significant digits ? sample 1 light-years with 15 significant digits ; or smthg like that
> 
thanks

___
Comment by [ballensr](https://code.google.com/u/109239043515023005526/), Oct 27, 2011
> Referring to the Wolfram examples in the 'cloud calculator help' page, entering "d x^4 dx" results in an integral result instead of the expected derivative result.

___
Comment by [wes.kirk](https://code.google.com/u/110052360472433130304/), Nov 1, 2011
> How do you store numbers?

___
Comment by project member [bwrobinett](https://code.google.com/u/104675968477008425363/), Nov 2, 2011
> @wes.kirk Like this: @x = 10

___
Comment by ncromer9, Dec 14, 2011
> how do you make a radical or square root??

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Dec 14, 2011
> "sqrt(9)", "sqrt 9", "2nd root 9", and "2 root 9" all work for square root. Similarly, "3rd root 27" and "4 root 256" work for other roots.

___
Comment by [jprevard](https://code.google.com/u/110457004427757296899/), Jan 6, 2012
> What does it mean when my result has a \/? My first guess is "quantity divided by" where quantity is some string of multiplied terms, but it is still not clear to me how it is used. Examples below:
> 
evaluate integral x^2 dx
> 
result x^3\/3+constant
> 
evaluate d sqrt(x-2)/dx
> 
result 1\/(2 sqrt(x-2))
> 
BTW Thanks :) Great tool!!

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Jan 10, 2012
> It appears to be a bug. It's not a letter "V", but rather a backslash followed by a slash. The backslash should not be there.

___
Comment by [rex.mueller](https://code.google.com/u/112469174380108363725/), Jan 24, 2012
> I love this tool and it has been amazing thus far. Is there a way to get a result as a proper fraction? Example:
> 
entered: ((148 7/16)-(147 1/8))-((145 7/8)-(147 1/4))
> 
result: 2.8675
> 
entered: ((148 7/16)-(147 1/8))-((145 7/8)-(147 1/4)) as fraction
> 
result: 43V16
> 
desired: 2 11/16
> 
Thank you

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Jan 24, 2012
> It's a bug. That "V" actually a "\" followed by a "/". The backslash is spurious. Pretty sure this has already been reported. Also pretty sure I haven't taken a serious look at the code recently.

___
Comment by ilpepis17, Jan 31, 2012
> how can i compute the scalar product or vector pruduct with 2 space vector?

___
Comment by [WebFox64](https://code.google.com/u/110803258111694595715/), Feb 8, 2012
> Since a while it cannot more calculate date differences like 2012.1.1 - 2012.2.8 which was working. Would be nice if that would work sometimes again

___
Comment by project member [bwrobinett](https://code.google.com/u/104675968477008425363/), Feb 8, 2012
> @WebFox64?: Wolfram asked us to stop sending queries to them. (See comments for issue 135 for details.)

___
Comment by leostedile, Feb 23, 2012
> I may be mistake but I might have found a bug. These two queries output the same thing on google but not on this calculator. 0.54*0+0.34*25+0.12**(25+35) (0.54*0)+(0.34*25)+(0.12**(25+35)) The first one yields 11.79 and the second one 15.7

___
Comment by project member [bwrobinett](https://code.google.com/u/104675968477008425363/), Feb 24, 2012
> @leostedile Thanks for reporting this!

___
Comment by bellest.ch, Mar 4, 2012
> Why not extend chromey-calculator with expressions like : date= time= day= month= year= time in phoenix=

___
Comment by Wholelotalove, Apr 21, 2012
> Is there a way to keep calculations as fractions?
> 
I've gotten the calculator to do this once, I forget how, but usually it converts everything to decimal (I need fractions for the algebra course I'm in)
> 
Also is there an easy way to convert a decimal into a fraction on the calculator?
> 
Thanks.

___
Comment by MINOOBADHEKA, Jun 7, 2012
> CAN I INSERT COMMENTS IN THE INPUT BOX FOR LATER REF. IN THE RESULT AREAS

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Jun 10, 2012
> @Wholelotalove - You may have been able to keep fractions when we still had WolframAlpha? integrated. They asked us to remove it because we don't make any money off of this extension, but WolframAlpha? wants to charge for access. You can still use wolframalpha.com though.
> 
@MINOOBADHEKA - You can type whatever you want in the calculator and press enter. If it's not calculable, you'll simple see "no result found" after your entry.

___
Comment by malcolm@equatemedia.com, Jun 27, 2012
> great extension. Two things: Is there a way to make it so the cursor automatically appears in the input field when selecting the extension? It does it when using the keyboard shortcut, but the shortcut seems to not always work. Small thing, but it currently takes two clicks to use it instead of just one

___
Comment by twwalter, Jul 19, 2012
> Currency conversions down seem to work as well as they used to ??

___
Comment by [k.jicha](https://code.google.com/u/115756467692491598677/), Jul 29, 2012
> Love it...but the calc does not know kpa eg '100kpa in psi' no result found, 1 bar to kpa no result found, 10 kpa to bar no result found. The same applies to Pa. Bar <> psi works flawlessly.

___
Comment by pbeekenEDU, Sep 3, 2012
> @k.ji...: **kPa** is not recognized by Google. **kPascals** and **kilopascals** are both recognized. Think of all the myriad combination of units. its tough to come up with a shorthand for all of them. :-)

___
Comment by [adlcruz](https://code.google.com/u/100228989003015146918/), Sep 24, 2012
> Great extension. So good I want to ask it the kind of things Google answer, other than calculations, like: "population of India" or "president of USA" ? .
> 
It would be great if you could make it do that.

___
Comment by [adlcruz](https://code.google.com/u/100228989003015146918/), Sep 24, 2012
> Uuups. It does give population of India...., but not text answers...

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Oct 21, 2012
> It shows only text answers. Not sure what adlcruz is talking about...

___
Comment by [whjiny](https://code.google.com/u/105011801138357717566/), Nov 20, 2012
> EnterKey? is not working!, so i can't anything. ( Windows7 , coolNovo )

___
Comment by [Christoph.Michael.Frei](https://code.google.com/u/115872404542451968551/), Dec 3, 2012
> Be careful! exp(-1) != 2.718281828459 Please, check how the input is send to google! If we have to check first, then it is not useful at all.

___
Comment by andreso123497, Dec 4, 2012
> how would i write a fraction like lets say 1/3 how???

___
Comment by [cherjr](https://code.google.com/u/109552546931128880665/), Dec 10, 2012
> "56 dollars in euros" stopped working...

___
Comment by [vicentej](https://code.google.com/u/112454929493611939019/), Dec 29, 2012
> same as guy above me ... i had used this calc all the time for simple currency conversions but now i've gotta open up a window with google. check it out: 5 eur in chf = no result found 800 gbp in chf = no result found

___
Comment by woutervabeelen, Mar 25, 2013
> if 10 childerens die in a car accident how many do survive: you get the answer "None"

___
Comment by bobmacinfrance, Apr 16, 2013
> Any European calcs other than US?

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Apr 21, 2013
> Sorry, don't understand the question.

___
Comment by [kalyan.sub](https://code.google.com/u/101749483668967871465/), May 13, 2013
> Can your language parser handle simple for loops, e.g. "for i=1 to 10 sqrt(i)" ?

___
Comment by [Andrew.Feoktistov](https://code.google.com/u/116884767613716186909/), Jun 19, 2013
> Currency conversion does not work anymore - have to open google to do it.

___
Comment by project member [bwrobinett](https://code.google.com/u/104675968477008425363/), Jul 3, 2013
> @kalyan.sub No loops
> 
@Andrew.Feoktistov Currency conversion should work again as of 6.1

___
Comment by the1cyrus, Sep 18, 2013
> How do you do cube roots with this calculator?

___
Comment by betzaleltropper, Dec 12, 2013
> does it accept the weather

___
Comment by LegoDrew, May 1, 2014
> How can you use fractions with this calculator?

___
Comment by [mishsha](https://code.google.com/u/110165941346293967336/), Nov 5, 2014
> Currency conversion does't work again

___
Comment by [warpito](https://code.google.com/u/108117974039758916202/), Dec 14, 2014
> Currency conversion still does not work, please fix.

___
Comment by [steve10brink](https://code.google.com/u/117284769325709145232/), Jan 10, 2015
> For some reason integrals don't work anymore. I tried some of the examples above and got back 'result not found'.

___
Comment by DrTankHead, Mar 13, 2015
> Simplify option??? It would be nice to have for ratios, fractions or any other use

___
Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Today (7 hours ago)
> @the1cyrus "3rd root 9" for cube root of nine.

___
Delete comment Comment by project member [iisi50mhz](https://code.google.com/u/112883484932274804054/), Today (6 hours ago)
> @steve10brink Integrals required Wolfram Alpha, who have asked us to stop sending queries to them. Internal support for integrals should become available when the Mk I client-side parser-solver is replaced with an established computer algebra system. Please see the Github site, as Google Code is closing: https://github.com/IIsi50MHz/chromey-calculator/issues