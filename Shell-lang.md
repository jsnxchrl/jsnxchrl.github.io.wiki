Bash has difficulties/quirks with how it deals with strings and the way that people use most commands are either often/sometimes wrong or require difficulty. Writing 
`ls | xargs anothercommand`
is terse way to work on many files, but can cause errors if file names contain any whitespace. Using for loops like
`for x in *; do
... some code ...
done` works, unless the directory contains no files, in which case a literal * is returned.

Using -exec with the find command is yet another way to workaround different requirements, but this redundancy works counter to the unix philosophy.

work, unless the directory are empty, in which case * will be returned literally (requiring the addition of a `[ -f $x ]` check to be stuck in there as boilerplate.

There's too many ways to do things, $(some command), calling bash -c recursively, echoing into stdin, setting to a variable and evaluating again (x=$(command), $x) that can be equivalent, but might also have subtly different semantics.

Using * globs based on files, unless there aren't any (above) or it's inside of [[ ]] conditionals, on the correct side of course. Likewise quotes affect other parts of the evaluation.

_______________________________________________________________________

Having a consistent type system will help many of these issues, which relate to using human-readable strings as a lingua franca. Clearly typed data and conversions (strong typing) are important for reasoning about the form of data.

Using explicit variables in a light-weight manner (e.g. lambdas) will help avoid confusion/errors over the string-interpolation method of xargs or even bash.

Since many of the tasks resolve around batches and streams of data, structures in the language should focus on making these as easy to work with as possible. For reference, bash currently will often utilize piping for transforming data streams, and use for loops for performing imperative iteration.

Syntactically and for ease of learning, syntax should relate to both bash, and from other popular/relevant scripting languages (e.g. python, ruby). 

Besides language, the application should be portable with few dependencies on the system. For a similar reason, the standard library ought to be small, and using external programs as in bash should be relatively easy, though internal functions should replace these when it improves safety/usability (such as with rm, or programs with easily-confused arguments)