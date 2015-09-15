<a name="example_1"></a>
# Example 1

This example will print `Hello World` to the console, we turned off `repeat` but if you go to example 2 you will see the same thing except repeat is on. To show you the different between repeats.

```js
combinator.register("ctrl+d",{
    title: "log a message",
    exec:function() {
        console.log("Hello World");
    },
    repeat:false
});
```

<a name="example_2"></a>
# Example 2

This example shows you the same thing as Example 1 except that we have repeat on, which is the default so we don't add it to our new command.

```js
combinator.register("ctrl+d",{
    title: "log a message",
    exec:function() {
        console.log("Hello World");
    },
});
```

<a name="sequence_callback"></a>
# Sequence Callback

This function will show you how the sequence callback works, which is a waiting function to run when we press a key that we chose.

```js
combinator.register("ctrl+d",{
    title: "log a message",
    exec:function(seq) {
        seq("b",function(){
            console.log("Hello World");
        });
    },
    repeat:false
});
```

<a name="triggering"></a>
# Triggering a combinator

So we have <kbd>ctrl</kbd> + <kbd>d</kbd> as a combinator above, so we'll use that for our next example. We will trigger this without a user pressing this combinator.

```js
combinator.trigger("ctrl+d");
```

The only difference is if we have a sequence we will still have to wait for the user to press, for example `b`, and then the message will appear.


<a name="textareainputs"></a># Texarea and Inputs

```js
combinator.register("ctrl+d",{
    title: "log a message",
    exec:function() {
        console.log("Hello World");
    },
    repeat:false,
    input: false
});
```

This will not run in any textarea or input or contenteditable element.

```html
   <div contenteditable></div> <!--Will not work here-->
   <input type="text"> <!--Will not work here-->
   <textarea></textarea> <!--Will not work here-->
```

But 

```js
combinator.register("ctrl+d",{
    title: "log a message",
    exec:function() {
        console.log("Hello World");
    },
    repeat:false,
    ignoreClass: "combinator-halt"
});
```

This will run in inputs, textareas, and contenteditable elements except where we see the class `combinator-halt`

```html
   <div contenteditable></div> <!--Will work here-->
   <input type="text" class="combinator-halt"> <!--Will not work here-->
   <textarea></textarea> <!--Will work here-->
```