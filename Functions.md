**The following functions are supported by the [[Equation Solver]] workflow:**  

<table>

<tbody>

<tr>

<th>Function</th>

<th>Description</th>

</tr>

<tr>

<td>abs</td>

<td>Absolute Value</td>

</tr>

<tr>

<td>acos</td>

<td>Arccosine</td>

</tr>

<tr>

<td>asin</td>

<td>Arcsine</td>

</tr>

<tr>

<td>atan</td>

<td>Arctangent</td>

</tr>

<tr>

<td>cos</td>

<td>Cosine</td>

</tr>

<tr>

<td>degrees</td>

<td>Convert radians to degrees</td>

</tr>

<tr>

<td>even</td>

<td>Rounds up to the nearest even integer</td>

</tr>

<tr>

<td>fact</td>

<td>Factorial – Example: fact(5) = 5 * 4 * 3 * 2 * 1</td>

</tr>

<tr>

<td>gcf</td>

<td>Greatest Common Factor (Included as an example math function)</td>

</tr>

<tr>

<td>log</td>

<td>log(number,base)</td>

</tr>

<tr>

<td>log10</td>

<td>Log Base 10 of a number</td>

</tr>

<tr>

<td>max</td>

<td>Maximum Value – Can take multiple parameters</td>

</tr>

<tr>

<td>min</td>

<td>Minimum Value – Can take multiple parameters</td>

</tr>

<tr>

<td>neg</td>

<td>_Internal Use_ A negative number neg 1 = -1</td>

</tr>

<tr>

<td>odd</td>

<td>Rounds up to the nearest odd integer</td>

</tr>

<tr>

<td>power</td>

<td>power(a,b) = a^b</td>

</tr>

<tr>

<td>radians</td>

<td>Convert degrees to radians</td>

</tr>

<tr>

<td>randbetween</td>

<td>A random number between the two numbers passed – Example: randbetween(1,10)</td>

</tr>

<tr>

<td>round</td>

<td>Rounds the number 1 to the number 2’s number of decimal places.</td>

</tr>

<tr>

<td>sign</td>

<td>1 if positive, 0 if 0, -1 if less than 0</td>

</tr>

<tr>

<td>sin</td>

<td>Sine</td>

</tr>

<tr>

<td>sqrt</td>

<td>Square Root</td>

</tr>

<tr>

<td>tan</td>

<td>Tangent</td>

</tr>

<tr>

<td>trunc</td>

<td>Remove anything after the decimal place.</td>

</tr>

</tbody>

</table>

**Adding more functions**  
More funcitons can be added in EqOperator.cs. Just add more lines to the static constructor. There are multiple constructors for adding new functions and operators. In EqOperator.cs there are also examples. Below is an example of how to add the log function:  

<div style="color: black; background-color: white;">

<pre>Operators.Add(<span style="color: #a31515;">"log"</span>, <span style="color: blue;">new</span> EqOperator(<span style="color: #a31515;">"log"</span>, TokenCategory.Function, 2, p => Math.Log(p[1], p[0])));
</pre>

</div>

Functions can also use custom methods, gcf is an example of using a function instead of a lamda expression:

<div style="color: black; background-color: white;">

<pre><span style="color: gray;">///</span> <span style="color: gray;"><summary></span>
<span style="color: gray;">///</span> <span style="color: green;">GCF is an example function to show how you can add more functions to this math library.</span>
<span style="color: gray;">///</span> <span style="color: gray;"></summary></span>
<span style="color: gray;">///</span> <span style="color: gray;"><param name="p"></span><span style="color: green;">The array of parameters</param></span>
<span style="color: gray;">///</span> <span style="color: gray;"><returns></span><span style="color: green;">The double result</returns></span>
<span style="color: blue;">private</span> <span style="color: blue;">static</span> <span style="color: blue;">double</span> GCF(<span style="color: blue;">double</span>[] p)
{
	<span style="color: blue;">var</span> i = <span style="color: blue;">new</span> <span style="color: blue;">int</span>[p.Length];
	<span style="color: blue;">var</span> min = 0;
	<span style="color: blue;">for</span> (<span style="color: blue;">var</span> j = 0; j < p.Length; j++)
	{
		i[j] = Convert.ToInt32(Math.Truncate(p[j]));
		<span style="color: blue;">if</span> (i[j] != p[j])
		{
			<span style="color: blue;">throw</span> <span style="color: blue;">new</span> ArgumentException(<span style="color: #a31515;">"Error: gcf paramters must be integers (whole numbers)."</span>);
		}
		<span style="color: blue;">if</span> (Math.Abs(i[j]) < min)
		{
			min = Math.Abs(i[j]);
		}
	}

	<span style="color: blue;">int</span> n;
	<span style="color: blue;">for</span> (n = min; n > 0; n--)
	{
		<span style="color: blue;">var</span> x = n;
		<span style="color: blue;">if</span> (i.All(t => x % t == 0))
		{
			<span style="color: blue;">return</span> x;
		}
	}
	<span style="color: blue;">return</span> 1;
}
</pre>

</div>