## Installation

- Install from npm
    ```Shell
    npm install pdrenderkit
    ```
- Or include via CDN
    ```HTML
    <script src="https://cdn.jsdelivr.net/gh/pardnchiu/PDRenderKit@[VERSION]/dist/PDRenderKit.js" copyright="Pardn Ltd">
    ```

## How to use

Auto Rendering: Load auto-rendering and automatically render data changes after detection.
| tag | description |
| --- | --- |
| {{value}} | Insert text into HTML tag and update the value based on data changes. |
| :path | Load HTML fragments from external files into the current page. |
| :html | Replace innerHTML of an element with text. |
| :for | Supports item in items, (item, index) in items, (key, value) in object.<br>Iterate through a data collection and generate corresponding HTML elements for repetitive data display. |
| :if<br>:else-if<br>:else | Show or hide elements based on specified conditions, adding multiple options for implementing branching logic. |
| :model | Bind data to form elements (e.g., input), automatically updating the data when input changes. |
| :hide | Hides elements, conditionally displaying them based on specific criteria. |
| :once | Executes the binding or operation only once. |
| :[attr] | Set element attributes such as ID, class, image source, etc.<br>For example: :id/:class/:src/:alt/:href... |
| @[event] | Add event listeners to execute specified actions when events are triggered.<br>For example: @click/@input/@mousedown... |
| :@[event] | Set event handlers for individual elements within a loop, allowing different event handling for each element. |

- ##### `:path` / `:html`
    *Make sure to disable local file restrictions in your browser or use a live server when you are testing `:path`.*
    - test.html
        ```html
        <h1>path heading</h1>
        <p>path content</p>
        ```
    - index.html
        ```html
        <body id="app">
            <section :path="./test.html"></section>
            <section :html="html"></section>
        </body>
        <script>
            const app = new PD({
                id: "app",
                data: {
                    html: "<b>innerHtml</b>"
                }
            });
        </script>
        ```
    - Result
        ```html
        <body id="app">
            <h1>path heading</h1>
            <p>path content</p>
            <section>
                <b>innerHtml</b>
            </section>
        </body>
        ```
- ##### `:for`
    - index.html
        ```html
        <body id="app">
            <ul>
                <li :for="(item, index) in ary" :id="item" :index="index">{{ item }} {{ CALC(index + 1) }}</li>
            </ul>
        </body>
        <script>
            const app = new PD({
                id: "app",
                data: {
                    ary: ["test1", "test2", "test3"]
                }
            });
        </script>
        ```
    - Result
        ```html
        <body id="app">
            <li id="test1" index="0">test1 1</li>
            <li id="test2" index="1">test2 2</li>
            <li id="test3" index="2">test3 3</li>
        </body>
        ```
- ##### Nested `:for` Loop
    - index.html
        ```html
        <body id="app">
        <ul>
            <li :for="(key, val) in obj">
                {{ key }}: {{ val.name }}
                <ul>
                    <li :for="item in val.ary">
                        {{ item.name }}
                        <ul>
                            <li :for="(item1, index1) in item.ary1">
                                {{ CALC(index1 + 1) }}. {{ item1.name }} - ${{ item1.price }}
                            </li>
                        </ul>
                    </li>
                </ul>
            </li>
        </ul>
        </body>
        <script>
            const app = new PD({
                id: "app",
                data: {
                    obj: {
                        food: {
                            name: "Food",
                            ary: [
                                {
                                    name: 'Snacks',
                                    ary1: [
                                        { name: 'Potato Chips', price: 10 },
                                        { name: 'Chocolate', price: 8 }
                                    ]
                                },
                                {
                                    name: 'Beverages',
                                    ary1: [
                                        { name: 'Juice', price: 5 },
                                        { name: 'Tea', price: 3 }
                                    ]
                                }
                            ]
                        },
                        home: {
                            name: 'Home',
                            ary: [
                                {
                                    name: 'Furniture',
                                    ary1: [
                                        { name: 'Sofa', price: 300 },
                                        { name: 'Table', price: 150 }
                                    ]
                                },
                                {
                                    name: 'Decorations',
                                    ary1: [
                                        { name: 'Picture Frame', price: 20 },
                                        { name: 'Vase', price: 15 }
                                    ]
                                }
                            ]
                        }
                    }
                }
            });
        </script>
        ```
    - Result
        ```html
        <body id="app">
        <ul>
            <li>food: Food
                <ul>
                    <li>Snacks
                        <ul>
                            <li>1. Potato Chips - $10</li>
                            <li>2. Chocolate - $8</li>
                        </ul>
                        </li>
                    <li>Beverages
                        <ul>
                            <li>1. Juice - $5</li>
                            <li>2. Tea - $3</li>
                        </ul>
                    </li>
                </ul>
            </li>
            <li>home: Home
                <ul>
                    <li>Furniture
                        <ul>
                            <li>1. Sofa - $300</li>
                            <li>2. Table - $150</li>
                        </ul>
                    </li>
                    <li>Decorations
                        <ul>
                            <li>1. Picture Frame - $20</li>
                            <li>2. Vase - $15</li>
                        </ul>
                    </li>
                </ul>
            </li>
        </ul>
        </body>
        ```
- ##### `:if`
    - index.html
        ```html
        <body id="app">
            <h1 :if="heading == 1">{{ title }} {{ heading }}</h1>
            <h2 :else-if="isH2">{{ title }} {{ heading }}</h2>
            <h3 :else-if="heading == 3">{{ title }} {{ heading }}</h3>
            <h4 :else>{{ title }} {{ heading }}</h4>
        </body>
        <script>
            const app = new PD({
                id: "app",
                data: {
                    heading: [Number|null],
                    isH2: [Boolean|null],
                    title: "test"
                }
            });
        </script>
        ```
    - Result: `heading = 1`
        ```html
        <body id="app">
            <h1>test 1</h1>
        </body>
        ```
    - Result: `heading = null && isH2 = true`
        ```html
        <body id="app">
            <h2>test </h2>
        </body>
        ```
    - Result: `heading = 3 && isH2 = null`
        ```html
        <body id="app">
            <h3>test 3</h3>
        </body>
        ```
    - Result: `heading = null && isH2 = null`
        ```html
        <body id="app">
            <h4>test </h4>
        </body>
        ```
- ##### `@event`
    - index.html
        ```html
        <body id="app">
            <button @click="test">test</button>
        </body>
        <script>
            const app = new PD({
                id: "app",
                event: {
                    test: function(e){
                        alert(e.target.innerText + " clicked");
                    }
                }
            });
        </script>
        ```
- ##### More Attributes
    `:padding`, `:margin`, `:border`, `:border-radius`, `:outline`, `:box-sahdow`, `:bg-image`, `:bg-attachment`, `:bg-blend-mode`, `:bg-clip`, `:bg-origin`, `:bg-position`, `:bg-position-x`, `:bg-position-y`, `:bg-repeat`, `:bg-size`, `:bg-color`, `:color`
- ##### Function 
    - ###### `LENGTH()`:
        - index.html
            ```HTML
            <body id="app">
                <p>Total: {{ LENGTH(array) }}</p>
            </body>
            <script>
                const app = new PD({
                    id: "app",
                    data: {
                        array: [1, 2, 3, 4]
                    }
                });
            </script>
            ```
        - result
            ```HTML
            <body id="app">
                <p>Total: 4</p>
            </body>
            ```
    - ###### `CALC()`:
        - index.html
            ```HTML
            <body id="app">
                <p>calc: {{ CALC(num * 10) }}</p>
            </body>
            <script>
                const app = new PD({
                    id: "app",
                    data: {
                        num: 1
                    }
                });
            </script>
            ```
        - result
            ```HTML
            <body id="app">
                <p>calc: 10</p>
            </body>
            ```
    - ###### `UPPER()` / `LOWER()`
        - index.html
            ```HTML
            <body id="app">
                <p>{{ UPPER(test1) }} {{ LOWER(test2) }}</p>
            </body>
            <script>
                const app = new PD({
                    id: "app",
                    data: {
                        test1: "upper",
                        test2: "LOWER"
                    }
                });
            </script>
            ```
        - result
            ```HTML
            <body id="app">
                <p>UPPER lower</p>
            </body>
            ```
    - ###### `DATE(num, format)`:
        - index.html
            ```HTML
            <body id="app">
                <p>{{ DATE(now, YYYY-MM-DD hh:mm:ss) }}</p>
            </body>
            <script>
                const app = new PD({
                    id: "app",
                    data: {
                        now: Math.floor(Date.now() / 1000)
                    }
                });
            </script>
            ```
        - result
            ```HTML
            <body id="app">
                <p>2024-08-17 03:40:47</p>
            </body>
            ```
- ##### 渲染完成 / Rendering completed
    ```html
    <body id="app"></body>
    <script>
        const app = new PD({
            id: "app",
            next: function () {
                console.log("Rendering completed");
            }
        });
    </script>
    ```