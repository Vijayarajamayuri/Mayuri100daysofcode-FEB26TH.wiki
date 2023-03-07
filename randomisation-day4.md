<h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; box-sizing: inherit; font-size: 42px; font-family: &quot;Segoe UI&quot;, Arial, sans-serif; font-weight: 400; margin: 10px 0px; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Python<span class="Apple-converted-space"> </span><span class="color_h1" style="box-sizing: inherit;">Random Module</span></h1><div class="w3-clear nextprev" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; box-sizing: inherit; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px;"><a class="w3-left w3-btn" href="https://www.w3schools.com/python/python_ref_glossary.asp" style="box-sizing: inherit; background-color: rgb(4, 170, 109); color: rgb(255, 255, 255); border: 1px solid rgb(4, 170, 109); display: inline-block; padding: 8px 19px; vertical-align: middle; overflow: hidden; text-decoration: none; text-align: center; cursor: pointer; white-space: nowrap; -webkit-user-select: none; font-size: 18px; font-family: &quot;Source Sans Pro&quot;, sans-serif; border-radius: 5px; float: left !important;">❮ Previous</a><a class="w3-right w3-btn" href="https://www.w3schools.com/python/module_requests.asp" style="box-sizing: inherit; background-color: rgb(4, 170, 109); color: rgb(255, 255, 255); border: 1px solid rgb(4, 170, 109); display: inline-block; padding: 8px 19px; vertical-align: middle; overflow: hidden; text-decoration: none; text-align: center; cursor: pointer; white-space: nowrap; -webkit-user-select: none; font-size: 18px; font-family: &quot;Source Sans Pro&quot;, sans-serif; border-radius: 5px; float: right !important;">Next ❯</a></div><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; box-sizing: content-box; height: 0px; overflow: visible; border-width: 1px 0px 0px; border-top-style: solid; border-top-color: rgb(238, 238, 238); margin: 20px -16px; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; box-sizing: inherit; margin-top: 1.2em; margin-bottom: 1.2em; font-size: 15px; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-family: Verdana, sans-serif;">Python has a built-in module that you can use to make random numbers.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; box-sizing: inherit; margin-top: 1.2em; margin-bottom: 1.2em; font-size: 15px; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-family: Verdana, sans-serif;">The<span class="Apple-converted-space"> </span><code class="w3-codespan" style="box-sizing: inherit; font-family: Consolas, Menlo, &quot;courier new&quot;, monospace; font-size: 15.75px; color: crimson; background-color: rgba(222, 222, 222, 0.3); padding-left: 4px; padding-right: 4px;">random</code><span class="Apple-converted-space"> </span>module has a set of methods:</p>

Method | Description
-- | --
seed() | Initialize the random number generator
getstate() | Returns the current internal state of the random number generator
setstate() | Restores the internal state of the random number generator
getrandbits() | Returns a number representing the random bits
randrange() | Returns a random number between the given range
randint() | Returns a random number between the given range
choice() | Returns a random element from the given sequence
choices() | Returns a list with a random selection from the given sequence
shuffle() | Takes a sequence and returns the sequence in a random order
sample() | Returns a given sample of a sequence
random() | Returns a random float number between 0 and 1
uniform() | Returns a random float number between two given parameters
triangular() | Returns a random float number between two given parameters, you can also set a mode parameter to specify the midpoint between the two other parameters
betavariate() | Returns a random float number between 0 and 1 based on the Beta distribution (used in statistics)
expovariate() | Returns a random float number based on the Exponential distribution (used in statistics)
gammavariate() | Returns a random float number based on the Gamma distribution (used in statistics)
gauss() | Returns a random float number based on the Gaussian distribution (used in probability theories)
lognormvariate() | Returns a random float number based on a log-normal distribution (used in probability theories)
normalvariate() | Returns a random float number based on the normal distribution (used in probability theories)
vonmisesvariate() | Returns a random float number based on the von Mises distribution (used in directional statistics)
paretovariate() | Returns a random float number based on the Pareto distribution (used in probability theories)
weibullvariate() | Returns a random float number based on the Weibull distribution (used in statistics)



The random module has a set of methods:

Method	Description
[seed()](https://www.w3schools.com/python/ref_random_seed.asp)	Initialize the random number generator
[getstate()](https://www.w3schools.com/python/ref_random_getstate.asp)	Returns the current internal state of the random number generator
[setstate()](https://www.w3schools.com/python/ref_random_setstate.asp)	Restores the internal state of the random number generator
[getrandbits()](https://www.w3schools.com/python/ref_random_getrandbits.asp)	Returns a number representing the random bits
[randrange()](https://www.w3schools.com/python/ref_random_randrange.asp)	Returns a random number between the given range
[randint()](https://www.w3schools.com/python/ref_random_randint.asp)	Returns a random number between the given range
[choice()](https://www.w3schools.com/python/ref_random_choice.asp)	Returns a random element from the given sequence
[choices()](https://www.w3schools.com/python/ref_random_choices.asp)	Returns a list with a random selection from the given sequence
[shuffle()](https://www.w3schools.com/python/ref_random_shuffle.asp)	Takes a sequence and returns the sequence in a random order
[sample()](https://www.w3schools.com/python/ref_random_sample.asp)	Returns a given sample of a sequence
[random()](https://www.w3schools.com/python/ref_random_random.asp)	Returns a random float number between 0 and 1
[uniform()](https://www.w3schools.com/python/ref_random_uniform.asp)	Returns a random float number between two given parameters
[triangular()](https://www.w3schools.com/python/ref_random_triangular.asp)	Returns a random float number between two given parameters, you can also set a mode parameter to specify the midpoint between the two other parameters
betavariate()	Returns a random float number between 0 and 1 based on the Beta distribution (used in statistics)
expovariate()	Returns a random float number based on the Exponential distribution (used in statistics)
gammavariate()	Returns a random float number based on the Gamma distribution (used in statistics)
gauss()	Returns a random float number based on the Gaussian distribution (used in probability theories)
lognormvariate()	Returns a random float number based on a log-normal distribution (used in probability theories)
normalvariate()	Returns a random float number based on the normal distribution (used in probability theories)
vonmisesvariate()	Returns a random float number based on the von Mises distribution (used in directional statistics)
paretovariate()	Returns a random float number based on the Pareto distribution (used in probability theories)
weibullvariate()	Returns a random float number based on the Weibull distribution (used in statistics)
