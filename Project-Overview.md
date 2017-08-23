
* [Introduction](#introduction)
* [Regular Meetings and Mentoring](#mentoring)
* [Project components and deadlines](#project)

<a name=introduction></a>
# Introduction

In previous programming assignments, you learned to make a topology, verify it, and run an experiment. Programming Assignment 3 is a bit different; it should give you a taste of the research process, in a way that connects paper-reading to code-writing.  Does a questionable result in a paper you read hold up when you replicate it?  What happens if you vary a parameter the original experimenter didn’t consider?  If you mix two pieces of work, what new effects occur?

These are the kinds of questions we want you to think about, and then answer with your own code and generate new results.  
This will be significantly harder than the previous assignments.  You will need to implement new code, modify existing code, and (possibly) coordinate with a mentor over email to replicate their results.

The goal of this assignment is to replicate research results published by other researchers, using an emulator like Mininet or Mahimahi running on Google Cloud or Amazon EC2.

You can see previous class projects here: <https://reproducingnetworkresearch.wordpress.com/>

**Much of this project is intentionally underspecified,** and we trust that you have the right attitude to do whatever it takes.  This could mean using a profiler, modifying the Linux kernel, implementing a custom simulator, or learning a new scripting language.  You will probably need to read a few papers outside of the class reading list as well.

**Your final deliverable will be a 2-4 page blog post** that describes your project, focused on a single question with a single result, but with enough backing figures, data, and explanation to convince us that you have done an experiment with trustworthy results.  That is, you shouldn’t just build a similar-looking figure and call it a day.  We want you to:
* Write a short paragraph on why you chosen the particular platform for your simulation/emulation.
* Replicate an existing result (good), show a limitation of the chosen platform that prevents you from replicating the result (negative results are equally good), or challenge the result in the paper with data (better), or produce a new result (even better).
* Implement experiments in a way that is easily replicated by others---ideally, another researcher can install it via a single script command, run it with a single command, and generate output graphics with a single command.
* Convince us that your experiments are valid.
* Explore new and illustrative avenues; for example, by studying the sensitivity of your result to its input, such as network topology, traffic parameters, line rates, and queue sizes.

An example project would be PA1, [Bufferbloat](https://web.stanford.edu/class/archive/cs/cs244/cs244.1156/pa1.html); it has a seeming simple, easily communicated result, but takes some careful measurement to get repeatable results.  

You have a lot of flexibility for this assignment. You can choose the paper to start from along with the results you will reproduce.

**Be wise and mindful of your (other) deadlines and other commitments before you decide your deliverable.**

<a name=mentoring></a>
# Regular Meetings and Mentoring
During the course of the assignment, you’ll have two meeting slots with the staff, one after the proposal is submitted, and one around the time the milestone is due.

* **You are required to attend your meeting slots.** The goal is to make sure you’re on track to completing the assignment.  **You are also encouraged to come to office hours of the assigned TA.**
* When possible, we’ll try to contact the authors of the original papers and try to put the team in touch with them. Depending on the case and time availability, the help might range from email correspondence to special G+/Skype sessions.

<a name=project></a>
# Project components and deadlines

Main components of this project:

0. [Proposal guidelines](proposal): You must get your project approved by teaching staff.
1. [Intermediate progress report](intermediate-report): The intermediate report should show progress towards the final project, and it should contain most of the background information to be included in your final report.
2. [Final report](final-report): The first dimension of this project is the **quality of your results**. Your final deliverable should communicate any changes or assumptions you had to make when generating your results, and you should compare your findings with the original work. You should also post your code publicly, and provide steps to reproduce your work.
3. [Peer validation](peer-validation): The second dimension of this project is the **reproducibility of your results**. During the course of this assignment, you will be assigned one other project. You must work with that team and replicate their result given only the blog post and the code made available. Finish early so your assigned validator can complete their task.

We will weight your grade more towards the thoroughness of your efforts, which is more important than the success of your final outcome.

## Presentations (optional)
You will also have a chance to present your work to your peers through a set of optional presentations held on the last day of class. Please see the [Student presentation guidelines](presentation) for details.

## Grading
Please look at our [grading guidelines](grading) for a guide to how this assignment will be graded.

## Deadlines
Please look at [this example page](example-project-timeline) for a comprehensive list of deadlines for this assignment.