# Table of contents

1. [General testing process](#general-testing-process)
2. [Essential classes](#essential-classes)

# General testing process

You can see the abstract testing algorithm in the code block below.

```javascript
for (test in tests) {
    result = invoke(test)
    if (not result.correct) {
        break
    }
}
```

As you can see, there are some methods that are invoked and return a result. The first failed test stops the whole testing. Let's see how to implement these methods.

# Essential classes

## StageTest

Every `hs-test-web` test should one way or another extend `StageTest` class (or extend another class that extends this one).

Example:
```javascript
class VirtualPianoTest extends StageTest { }
```
