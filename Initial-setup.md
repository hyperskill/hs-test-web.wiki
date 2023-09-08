### JavaScript

To build a project, we use `node`. Using `node` version 12 and above is required. A typical project with several stages with JavaScript tests looks like this:

```
Webstorm_project_folder
    .idea
        --Idea internal files--
    node_modules
        --dependencies--
    package.json
    Project_name
    |   stage1
    |   |   src
    |   |   |   --user files--
    |   |   test
    |   |       --test files--
    |   stage2
    |   |   src
    |   |   |   --user files--
    |   |   test
    |   |       --test files--
    |   ...
    |   stageN
    |   |   src
    |   |   |   --user files--
    |   |   test
    |   |       --test files--
```

As you can see, the project is divided into stages. Each stage does not overlap with other stages in any way. The `src` package is intended for the user to write his code to the project. The `test` folder is intended for writing tests to the project stage.

So, the initial setup for writing tests for a web project is as follows (let's say you're writing tests for the Tic-Tac-Toe project):

```
Idea_project
    package.json
    Tic-Tac-Toe
    |   stage1
    |   |   src
    |   |   |   index.html
    |   |   test
    |   |       test.js
```

The file `index.html` can contain some initial code for the student. He'll see it the first time he opens the project. Usually, this file looks like this for a student when opening a project for the first time:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Hello, World!</title>
</head>
<body>

</body>
</html>
```

But you **will need to implement** the project stage in this file. Since you will need to check whether your tests work or not.

Below is an initial example of the `test.js` file:

```javascript
const path = require('path');
const pagePath = path.join(__dirname, '../src/index.html');
const {StageTest, correct, wrong} = require('hs-test-web');

class Test extends StageTest {

    page = this.getPage(pagePath)

    tests = [
        this.page.execute(() => {
            // test #1
        }),
        this.page.execute(() => {
            // test #2
        }),
        this.page.execute(() => {
            // test #3
        })
    ]

}

it("Test stage", async () => {
        await new Test().runTests()
    }
).timeout(30000);

```

The test code is executed **inside the browser context**, not in the node context, so you cannot use any node functions here despite the fact that IDE shows that you can. Local variables are not shared between tests, but global variables are shared. Every test should return either `correct()` or `wrong(message)` and `message` will be shown to the user after the end of the test. Here's an example of 3 tests of the first stage in the `Virtual Piano` project. Notice the global variable `this.innerBodyElements` that is visible across all the tests.

``` JavaScript
// Test #1
this.page.execute(() => {
        let bodyNodes = Array.from(document.body.childNodes);
        this.innerBodyElements = bodyNodes.filter(
            e => e.nodeType === Node.ELEMENT_NODE);

        let len = this.innerBodyElements.length;

        return len === 7 ?
            correct() :
            wrong(`There should be 7 elements in the body of the HTML document, found: ${len}`)
    }
),
// Test #2
this.page.execute(() => {
    let failNum = 0;
    let failElem = '';
    let i = 0;
    for (let elem of this.innerBodyElements) {
        i++;
        elem = elem.nodeName.toLowerCase();
        if (elem !== 'kbd') {
            failNum = i;
            failElem = elem;
            break;
        }
    }

    return failNum === 0 ?
        correct() :
        wrong(`Element #${failNum} is not <kbd> element, it's <${failElem}>`);
}),
// Test #3
this.page.execute(() => {
    let failNum = 0;
    let textInside = '';
    let i = 0;
    for (let elem of this.innerBodyElements) {
        i++;
        elem = elem.innerHTML;
        if (elem.length !== 1) {
            failNum = i;
            textInside = elem;
            break;
        }
    }

    if (failNum === 0) {
        return correct();
    }

    if (textInside.length === 0) {
        return wrong(`Element #${failNum} is empty, ` +
            `but should contain a single letter.`);
    }

    return wrong(`Element #${failNum} contains ${textInside.length} symbols, ` +
        `but should contain a single letter. The text inside element is:\n"${textInside}"`);
})
```

Below is `package.json` file that you can use that contains minimal dependencies needed for any project.

```
{
  "devDependencies": {
    "mocha": "^10.2.0",
    "hs-test-web": "https://github.com/hyperskill/hs-test-web/archive/release.tar.gz",
    "puppeteer": "^21.0.0"
  },
  "scripts": {
    "test": "mocha"
  },
  "type":"module"
}
```

### Creating project in JetBrains Academy

You are not limited to using the JetBrains Academy plugin when creating tests for a project (you can just create a regular Web Storm project), but with the JetBrains Academy plugin, it may be more convenient.

To create a project with the JetBrains Academy plugin, you need to download install it from the market. Open `Settings -> Plugins -> Marketplace -> JetBrains Academy` and install the plugin.

<img src="https://github.com/hyperskill/hs-test-web/assets/15626004/2cc0fed7-1fe2-4a46-8874-57967fd1270b" width="700">


To create a project, you need to click `File -> Learn and Teach -> Create New Hyperskill Course`

<img src="https://sun2-3.userapi.com/sKun-5a1nPpxItaQpCvdxoduuVGTfWxDNbSSqw/MaZ4nScjlTc.jpg" width="700">

Set the title and click `Create`.

<img src="https://sun2-4.userapi.com/b8SFgbLROZsyjxZQ3-nBb1B72Y4UA9KoQWVNVA/c0XJPAPi69U.jpg" width="700">

This is how your project should look like for now. Please, don't touch `.yaml` files - they are internal for the JetBrains Academy plugin.

<img src="https://sun2-4.userapi.com/XKrID3eTvzdlMM077T2C8SnT1uwWwtIMoYT6ug/fgPf2ZizwbY.jpg" width="700">

Next, you need to delete `lesson1` and `package-lock.json`. You should end up with a single file `package.json`. Replace the contents of this file with what was given above.

Then, you should create a so-called `Framework Lesson` and give it a name like a project name. For this, you need to create a new `Lesson` and choose `Framework lesson` in the dialog.

<img src="https://sun2-4.userapi.com/ILAsfIxMEzO0NYeaPRv5XD4LcS8cPZKK_J7DsQ/rL3lh9MX60U.jpg" width="700">

<img src="https://sun2-4.userapi.com/gSiyTt8E9-Z7wBa-q6c9q3VzLO5167kPEVaFhQ/-LeVhkVfUfI.jpg" width="700">

Then, you should create a new `Task` inside this `Framework Lesson` and give it the name `stage1`. The task type should be `Edu`.

<img src="https://sun2-3.userapi.com/cIYKB3_ZeFalEthbVy80Fw5H2jC1alKJlAJjJQ/3ToDnxa0k_8.jpg" width="700">

<img src="https://sun9-23.userapi.com/FLG0MjW3-HfM6jg9VoDx9XkE8e_c0yBaW2jHYg/3-QeAkSLbUw.jpg" width="700">

Then remove `task.js` and `hstest/test.java`, create folders `test`, `src` create files `src/index.html`, and `test/test.js` and replace the contents of these files with what was provided above. Notice, that you need to name folder and file appropriately your project theme, don't stick to `Tic-Tac-Toe`. This is just an example. You should end up with the following configuration:

<img src="https://sun9-68.userapi.com/svrqBvswXeBbKN8FavWzX4jW882DDTYvY-WVpQ/QbuNl4p07u4.jpg" width="700">

To create tests for the second stage, click on `Framework Lesson` named `Tic-Tac-Toe` and add a new `Task`. Name it `stage2`. Your result should look like the following:

<img src="https://sun9-50.userapi.com/NGZXHu0SCKLiF7CvHD4-VUmPJOoKNJwc3x5Pew/tmK0c_wpAF0.jpg" width="700">

You created an initial setup and ready to write tests!

After you finished creating your project, you need to upload it to Cogniterra. To do this, please click on a project name (the one with 4 squares, not to the one with a book), and click `Course Creator` -> `Upload Hyperskill Lesson to Cogniterra`.

<img src="https://sun9-55.userapi.com/impg/URK_yAGuZJmbCjLPZqgwwuxG40RHd9IDxFrg-w/NnhCQ1eXUCo.jpg?size=2228x973&quality=96&sign=edc7506ce4310b9b1762a2f4d91d0dd7&type=album" width="700">
