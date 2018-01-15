Good commit messages serve at least three important purposes:

1. To speed up the review process.

1. To help us write a good release note.

1. To help the future maintainers of Collaboration Contracts to find out why a particular change was made to the code or why a specific feature was added. - NOTE: That future maintainer might be you.

Structure your commit message like this:

From: [[http://git-scm.com/book/ch5-2.html]]

> ```
> Short (50 chars or less) summary of changes
> 
> More detailed explanatory text, if necessary.  Wrap it to about 72
> characters or so.  In some contexts, the first line is treated as the
> subject of an email and the rest of the text as the body.  The blank
> line separating the summary from the body is critical (unless you omit
> the body entirely); tools like rebase can get confused if you run the
> two together.
> 
> Further paragraphs come after blank lines.
> 
>   - Bullet points are okay, too
> 
>   - Typically a hyphen or asterisk is used for the bullet, preceded by a
>     single space, with blank lines in between, but conventions vary here
> ```

DO
--
* Make sure each commit represents one logical add, change, or fix.
* Write the summary line and description of what you have done as if you were commanding someone.
* * Start the line with "Fix", "Add", "Change" instead of "Fixed", "Added", "Changed".
* Always leave the second line blank.
* Line break the commit message.

DON'T
-----
* Don't end the summary line with a period - it's a title and titles don't end with a period.

References
----------
The following blog post is a good overview of commit messages:

"How to write a commit message":https://chris.beams.io/posts/git-commit/
