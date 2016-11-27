# Dealing with bugs in our project

There is nothing fixed when speaking about dealing with bugs in Scrum.
There are different approaches and usually they depend on the type of project and
the type of bugs been found.

In that sense, I would like to propose an approach that I thing it could fit well
in our development process.

## Identifying bugs

The first thing that we should consider is which kind of bug are we going to deal
with: Is it a blocking issue? Is it a well known bug? Or an unknown one?
Depending on each case, we will proceed in one way or another.

## Case 1: Blocking issue

Starting from the beginning, if we find a bug, we should first consider if this
is a blocking issue or not. By blocking I mean if this bug is preventing our
application to run, or if this issue is blocking our development.
If that's the case, then obviously we must fix it. It will be our priority, otherwise
we will not be able to produce anything else.

The way of handling this kind of issues in our Scrum will be adding an Unplanned
task to our iteration, and once we have fixed the bug, we should add the amount of
work that this fix has supposed (using estimation points).

That will allow us to track the work done, in order to make it clear for our scientist
responsible to identify were we spend our time but without preventing us of doing
the most important thing which is to fix the blocking issues.

## Case 2: Non-blocking issues

If we are facing a non-blocking issue, then we still need to consider a couple of
things: Is this a known issue easy to fix? Is it known but hard to fix?
Or is an unknown issue?

For the first case, if we already know what do we need to do in order to fix the
bug and it doesn't represent a big amount of time (something less than an hour),
then we can also proceed like in the first case and fix it directly, just adding
the unplanned task to the Scrum.

On the other hand, if we already known the issue but it's hard to fix, or we
don't know the reason of the bug and it needs further investigation, then we should
continue working on our scheduled tasks, and add this bug to the github issues.
(Remember that it was a non-blocking issue, so we don't really need to address it at the moment.)

Later on, during the next planning meeting, it could be agreed with our Scientist
Responsible (a.k.a. Product Owner) the amount of work that we can invest in fixing
bugs during the next iteration.
