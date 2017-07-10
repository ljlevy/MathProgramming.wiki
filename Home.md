Welcome to the MathProgramming wiki!

You will find here some exiting examples of how to program mathematics using different languages: Java, javascript, Python, C++, Qt ... and **display the result in an animation**.


# Eratosthene sieve.

A first example that needs grahpical representation is based on Eratosthene sieve.

![Sieve](http://mathwebs.com/MathProgramming/MathJs/images/crible.jpg)

  The question is : Is Java or Javascript more accurate to develop this sieve with a graphic animation ?
  See [this link](http://mathwebs.com/ApprendreEnMaternelle/Exercices/Erathostene/java_ou_javascript.php) for more details

* In Java, the implementation is based on awt and swing library.
  It is based on Jpanel and Jframe class.
  All circles, rectangles, grid, strings are drawn in an instance of grid class.
  No difficulty in threading as the animation uses a sleep duration in a loop.
  The difficulty is only to know how the graphic layers are displayed in Java, to refresh the drawing using a repaint call.

* In javascript, all things are very simple using css and dynamic table cells/rows building.
  The difficulty is in the animation synchronization, as it is not possible to  wait for a while.
  Events should be asynchronous using callbacks and closures (to pass parameters).

   See demo here in Javascript : [Sieve demo in JavaScript](http://mathwebs.com/ApprendreEnMaternelle/Exercices/crible_Eratosthene.php)
