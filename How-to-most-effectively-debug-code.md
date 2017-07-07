**REMEMBER**
Classics on software development like The Pragmatic Programmer and Code Complete basically argue for the same approach: **every error is an opportunity to learn**, almost always about yourself (because only beginners blame the compiler/computer first). 

1.Determine if there really is a bug. A bug is ALWAYS a difference between system behavior and requirements; the tester ought to be able to articulate expected and actual behavior. If he is unable to provide support for the expected behavior, there is no requirement and there is no bug-- just someone's opinion. Send it back.

2.Consider the possibility that the expected behavior is wrong. This could be due to a misinterpretation of the requirement. It could also be due to a defect in the requirement itself (a delta between a detailed requirement and a business requirement). You can send these back too.

3.Isolate the problem. Only experience will teach you the fastest way to do this-- some people can almost do it with their gut. One basic approach is to vary one thing while keeping all other things constant (does the problem occur on other environments? with other browsers? in a different test region? at different times of the day?) Another approach is to look at stack dumps or error messages-- sometimes you can tell just by the way it is formatted which component of the system threw the original error (e.g. if it's in German you can blame that third party you work with in Berlin).

4.If you have narrowed it down to two systems that collaborate, inspect the messages between the two systems via traffic monitor or log files, and determine which system is behaving to spec and which one is not. If there are more than two systems in the scenario, you can perform pairwise checks and work your way "down" the application stack.

5.The reason why isolating the problem is so critical is that the problem may not be due to a defect in code that you have control over (e.g. third party systems or the environment) and you want to get that party to take over as quickly as possible. This is both to save you work and to get them on point immediately so that resolution can be achieved in as short a time frame as possible. You don't want to work on an issue for ten days only to find it's really an issue with someone else's web service.

6.If you have determined that there really is a defect and it really is in code that you control, you can further isolate the problem by looking for the last "known good" build and inspecting source control logs for changes that may have caused the issue. This can save a lot of time.

7.If you can't figure it out from source control, now is the time to attach your debugger and step through the code to figure it out. Chances are by now you have a pretty good idea of the problem anyway.


Once you know where the bug is and can think of a fix, here's a good procedure for fixing it:

  1.  Write a unit test that reproduces the problem and fails.

  2.  Without modifying the unit test, make it pass (by modifying application code).

  3. Keep the unit test in your test suite to prevent/detect regression.
