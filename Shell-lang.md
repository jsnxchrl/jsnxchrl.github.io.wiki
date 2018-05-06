Bash is error-prone. The easiest commands are often wrong:

* Writing 
`ls | xargs anothercommand`
is terse way to work on many files, but can cause errors if file names contain any whitespace, since xargs splits on whitespace.

* Using for loops like
`for x in *; do
... some code ...
done` 
works, unless the directory is empty, in which case * will be returned literally (requiring the addition of a `[ -f $x ]` check to be stuck in there as boilerplate).

* Using find with the -exec flag can cover many use cases as well, but it adds its own special syntax. This redundancy works counter to the Unix philosophy, and does not integrate well with other features.

There are many ways to work with recursive commands, including using `$(command)`, piping, and calling `bash -c` recursively. These perform the same task, but with subtly different semantics.

Ultimately, these issues spring from the over-reliance on using untyped, human-readable string for communication with bash and between processes. Because there is no explict separation between text, features and applications decide independently how to handle different cases. Because the syntax for calling processes does not make explicit the argument list, users are forced to contemplate the exact way that strings will be grouped and parsed. This is made more difficult due to inconsistencies in how applications handle these arguments, (for the reason above).
_______________________________________________________________________
To alleviate this issues:

* A consistent type system will help many of these issues, which relate to overreliance on human-readable strings as a lingua franca. Clearly typed data and conversions (strong typing) are important for reasoning about the form of data.

* Using explicit variables in a light-weight manner (e.g. lambdas) will help avoid confusion/errors over the string-interpolation method of xargs or even bash.

* Since many of the tasks resolve around batches and streams of data, structures in the language should focus on making these as easy to work with as possible. For reference, bash currently will often utilize piping for transforming data streams, and use for loops for performing imperative iteration.

_______________________________________________________________________

Syntactically and for ease of learning, syntax should relate to both bash, and from other popular/relevant scripting languages (e.g. python, ruby). 

Besides language, the application should be portable with few dependencies on the system. For a similar reason, the standard library ought to be small, and using external programs as in bash should be relatively easy, though internal functions should replace these when it improves safety/usability (such as with rm, or programs with easily-confused arguments)