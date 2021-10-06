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


All of the classes and methods we will discuss below can be imported from the `hs-test-web` module:

```javascript
const {StageTest, ReactTest, correct, wrong} = require("hs-test-web")
```


## StageTest

Every `hs-test-web` test should one way or another extend `StageTest` class (or extend another class that extends this one).

Example:
```javascript
class VirtualPianoTest extends StageTest { }
```

## ReactTest

This class is used to test React projects. The test class for the React project should import `ReactTest` class. 
The features of testing React projects are described in the section React Project

Example:
```javascript
class MineSweeperTest extends ReactTest { }
```

## CheckResult

`CheckResult` object represents the result of the test. In case of a failed test, a special message will be shown to the user that should be specified in tests. This message is called `feedback`. It should be understood that the `correct()` method is a short form of `CheckResult.correct()`. The same for `wrong()` method.


If a user's program failed the test feedback should be shown to the user to help to resolve their problem or to find a mistake. Please, do not write feedbacks like `Wrong answer` or `Try again` - such feedbacks are useless for the user. For example, instead of `Your answer is wrong` you can help the user by providing clearer feedback: `Cannot find element with class 'container'`. See the difference: in this case, it becomes obvious for the user that they may be somehow missed class name of an HTML element. Remember that `Hyperskill` is a learning platform and feedbacks of tests **must** help the user to spot the mistake.

Example:

```javascript
const {StageTest, correct, wrong} = require("hs-test-web")
const pagePath = 'file://' + path.resolve(__dirname, './index.html');

class Test extends StageTest {

    page = this.getPage(pagePath)

    tests = [
        this.page.execute(() => {
            let containerElements = document.getElementsByClassName('container');     
            
            if (containerElements.length === 0) {
                return wrong(`Cannot find element with class 'container'`);
            } else if (containerElements.length > 1) {
                return wrong(`Found ${containerElements.length} elements with class 'container'` +
                    `, the page should contain just a single such element.`);
            }       

            return correct()
        })
     ]
}
```

## WrongAnswer, TestPassed

| :warning: These classes are supported only in `Node.js` context |
| --- |

These exceptions are very useful if you want to finish testing being deep into several methods. It can be useful if you are under a lot of methods and don't want to continue checking everything else.

Throwing `WrongAnswer` exception will be treated like returning `CheckResult.wrong(...)` object. It can be used often. It is recommended to use this class everywhere instead of `CheckResult.wrong(...)`

Throwing `TestPassed` exception will be treated like returning `CheckResult.correct()` object. It is used rarely.

Examples:
```javascript
throw new WrongAnswer("Count should be 42, found " + count);
throw new TestPassed();
```


