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

🍅 Описать метод `getPage` и поле `tests`

## ReactTest

This class is used to test React projects. The test class for the `React` project should extend `ReactTest` class. 
The features of testing React projects are described in the section React Project

Example:
```javascript
class MineSweeperTest extends ReactTest { }
```

🍅 Описать поля с параметрами запуска Рекат приложения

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

# Testing contexts

There are two types of the context where the test cases are executed.

## Browser context

🍅 Объяснить когда запускается браузер и открываются страницы

The test cases are executed inside of the browser on the chosen page. You can imagine that you are running code in the DevTools console. To run the test case on a page you should call its `execute()` method that accepts the arrow function. Inside the arrow function, you should write a code that will be executed on the page:

```javascript
const {StageTest, correct, wrong} = require('hs-test-web');

class Test extends StageTest {

    mainPage = this.getPage(URL)

    tests = [
        this.mainPage.execute(() => {
            // this code will be executed on the 'mainPage' page.
            const element = document.getElementById('wrapper')
            return correct()
        })
    ]
}
```

We recommend using the browser context to check elements for their existence, styles, and attributes. Because when interacting with HTML elements, e.g. when you click on them, the page may reload or redirect to another page. In this case, page context will be destroyed and further code execution will be impossible, which will lead to errors. To avoid such challenges we recommend you to use `Node.js` context (environment) to interact with HTML elements.

## `Node.js` context (environment)

In the `Node.js` context you can interact with a page object itself. You can reload the page, navigate between web pages, and so on. To execute test case in the Node.js environment you should use `execute()` method of the `node` field that comes with `StageTest` class:

```javascript
class Test extends StageTest {

    tests = [
        this.node.execute(async () => {
            // this code will be executed in the Node.js context

            const inputField = await this.page.findById('input-text')
            await inputField.inputText('test text content!')
            const updateTextButton = await this.page.findById('update-text')

            await updateTextButton.click()

            const textDiv = await this.page.findById('text-from-input')
            if (await textDiv.textContent() !== 'test text content!') {
                return wrong('wrong text content!')
            }

            return correct()
        })
    ]
}
```

### Tests executed in the context of the browser and `Node.js` can be combined

```javascript
class Test extends StageTest {

    page = this.getPage(pagePath)

    tests = [
        this.node.execute(() => {
            return correct()
        }),
        this.page.execute(() => {
            return correct()
        })
    ]
}
```

###  Accessing browser context from the `Node.js`

Sometimes you might need to get some data from the browser context and process it in the `Node.js` using special modules. It can be done by calling `evaluate()` execute method of the needed `Page` object:

```javascript
class Test extends StageTest {

    page = this.getPage(pagePath)

    tests = [
        this.page.execute(() => {
            this.getPixels = () => {
                const canvas = document.getElementsByTagName("canvas")[0];
                if (canvas.width !== 30 || canvas.height !== 30) {
                    return wrong("After uploading an image into canvas it has wrong size!")
                }
                const ctx = canvas.getContext("2d");
                return ctx.getImageData(0, 0, canvas.width, canvas.height).data;
            }
            return correct()
        }),
        this.node.execute(() => {
            let userPixels = await page.evaluate(() => {
                return this.getPixels()
            });

            let realPixels = await pixels(brightnessTestImage)

            let compareResult = comparePixels(userPixels, realPixels.data);
            if (!compareResult) {
                return wrong("After increasing brightness of the image it has wrong pixel values!")
            }

            return correct()
        })
    ]
}
```

It is possible that the required data may not exist in the context of the browser. In this case you can return `wrong(message)` and the test in `Node.js` will fail with feedback message:

```javascript
this.node.execute(async () => {

    await this.page.evaluate(async () => {
        return wrong('wrong result!') // will fail the test
    })

    return correct()
})
```

Also you can pass the test by returning `correct()` from the browser context:

```javascript
this.node.execute(async () => {

    await this.page.evaluate(async () => {
        return correct() // will pass the test
    })

    return wrong('wrong result!')
})
```

🍅 Описать методы для нахождения и взаимодействия с элементами в Нод.джээс

🍅 Мультистраничное тестирование.