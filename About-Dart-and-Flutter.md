Why use Dart instead of Java?
(source: https://hackernoon.com/why-i-moved-from-java-to-dart-8f3802b1d652)

1. Dart SDK - 
Biggest complaint about Java was the SDK library.  Most of time, the best way 
to write Java was to bring in 3rd party libraries.

Here's Java example, using 3rd party FluentIterable library:

print(
	[1, 2, 3].where((x) => x.isOdd).map((x) => x + 10));
-->
(11,13)

Code above is also a Dart code without any 3rd party library.


2. Callbacks, Futures, async/await
//TODO

3. Many features that makes life easier
//TODO

4. Dart is still moving forward
Improvments in Dart is still ongoing. It recentely got new generic method syntax, just after
addition of async/await.

-------------------------------------------------------------------------------------------------
What's so cool about Dart?
(https://thewebivore.com/3-reasons-darts-cool-flydart/)

1. No undefined, no truthy.
Dart is designed for the web.  For most environments that don't even support Dart, Dart will
automatically be compiled into JavaScript. 
Writting in Dart instead of JavaScript helps you to not worry about the ambiguousness in 
"undefined" and "truthy" values.

2. Operator overriding
In Dart you can even override operators. Example:

Cat operator +(Cat other) {
  return new Kitten(dna + other.dna);
}

3. You can actually see errors!
Dart provides error messages that actually makes sense, thus less time trying to figure out
what the heck is going on.

-------------------------------------------------------------------------------------------------
Why Flutter uses Dart?
(source: https://hackernoon.com/why-flutter-uses-dart-dd635a054ebf)

- Dart is Ahead of Time (AOT).
Dart is compiled directly into machine code.
This make Flutter fast, and everything can be customized.

- Dart can be Just In Time (JIT).
It allows Flutter to include "hot reload", which helps to quickly and experiment, build UIs,
add features, and fix bugs.

(more to be added)