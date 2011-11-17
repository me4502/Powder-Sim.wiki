---------------------------------------------------------------------------
Fancy Fire is a feature that has been added to Powder-Sim, It allows 
elements to burn different colours using the new graphics system.

### Reactions:

**NITR** Burns green<br />
**ALCO** Burns White<br />
**COAL** Burns a deep red<br />
**FRAN** Burns blue<br />

<br /><br />

## Development:
This section will teach you how to use fancy fire for elements you have 
created your self. (For a tutorial on creating elements [Click Here](https://github.com/me4502/Powder-Sim/wiki/_pages))

So lets assume you have created your element. Now what you want to do is 
make it burn green. It is a lot easier than you think.

Open **fire.c** (/src/elements/fire.c) near the top you should see a lot 
of else if statements. something like:

<pre>
if (cpart-> tmp == PT_ALCO)
{
	fr = 0;
	fg = 0;
	fb = 0;
}
else if (cpart-> tmp == PT_COAL || cpart-> tmp == PT_BCOL)
{
	fr = 1;
	fg = 2;
	fb = 2;
}
else if (cpart-> tmp == PT_NITR)
{
	fr = 2;
	fg = 1;
	fb = 2;
}
else if (cpart-> tmp == PT_FRAN)
{
	fr = 2;
	fg = 2;
	fb = 1;
}
else
{
	fr = 0;
	fg = 1;
	fb = 2;
}
</pre>

so each element has an else if statement. You want to add the else if 
statement for your element after the **last** else if statement and **before** 
the else (the **last** one) statement. I'm going to use WOOD as an example

<pre>
if (cpart-> tmp == PT_ALCO)
{
	fr = 0;
	fg = 0;
	fb = 0;
}
else if (cpart-> tmp == PT_COAL || cpart-> tmp == PT_BCOL)
{
	fr = 1;
	fg = 2;
	fb = 2;
}
else if (cpart-> tmp == PT_NITR)
{
	fr = 2;
	fg = 1;
	fb = 2;
}
else if (cpart-> tmp == PT_FRAN)
{
	fr = 2;
	fg = 2;
	fb = 1;
}
else if (cpart-> tmp == PT_WOOD)
{
	fr = 0;
	fg = 0;
	fb = 0;
}
else
{
	fr = 0;
	fg = 1;
	fb = 2;
}
</pre>

But what really is this? This is the data for an array. So what we are saying 
is that if the element is wood, then use this as the colour of the flame when 
it burns.

<pre>
else if (cpart-> tmp == PT_WOOD) /* This tells it that we are talking about wood. */
{
	fr = 0; /* This is the colour data for when the wood burns. */
	fg = 0;
	fb = 0;
}
</pre>

So what do fr, fg abd fb mean? and no, fb does not mean facebook. They all 
have f as a prefix. This f stands for fire, then rest (r, g, b) are the 
colours red, green and blue. So fb means fire blue. And fg and fr mean
fire green and fire red. So if we wanted it to burn green we would do 
something like:

<pre>
else if (cpart-> tmp == PT_WOOD)
{
	fr = 2;
	fg = 0;
	fb = 2;
}
</pre> 

This code will give the flame a nice greeny colour. If you wanted it red 
you would do:

<pre>
else if (cpart-> tmp == PT_WOOD)
{
	fr = 1;
	fg = 2;
	fb = 2;
}
</pre>

Get it? If not, don't worry! Just log onto our IRC channel **#powdersim** on freenode 
and ask one of the developers (all developers are either OPed or Voiced). 
Or you can always ask on our thread on the TPT forums.

---------------------------------------------------------------------------
