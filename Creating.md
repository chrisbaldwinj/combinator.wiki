#Creating

  When first starting with Combinator you should know each various files we have, we have two different files both unminified and minified. These files are `combinator.js` and `combinator_debug.js`, by the file name I'm sure you can tell one is for debugging the other is for production. So while the debug file will work for production files I suggest to stick with the smaller of the two which is the regular combinator file. 

  <a name="which_file"></a>So which combinator should you use? Well if you are first getting started you can go ahead and use the [combinator_debug.js](https://github.com/chrisbaldwinj/combinator/blob/master/combinator.js) file. This will help you easily understand what is going on and if any erroneous actions occur we can simply look at the developers panel for this. Once you get ready for production go a head and switch to the regular smaller version [combinator.js](https://github.com/chrisbaldwinj/combinator/blob/master/combinator.js) which has no debugging option. Now as far as minified and unminified goes, minified has no notes so you can't really read the code, the unminified versions have notes in both the debug file and the regular file.


<a name="where_file"></a>Once you've decided on which file you want to use, place the file in the head of your document. We don't need to wait for the DOM to load for the initial loading of the file.

```html
<head>
    <title>My First Page!</title>
    <script src="myDirectory/combinator.min.js"></script>
</head>      
```

<a name="how_to"></a>Now you can start creating a new document, we suggest creating a new document in the case you have to look anything over it's easier for you to read. So we'll create a new file called `my_combinator.js`

```js
    combinator.register("ctrl+a",{
        title:"log a message",
        repeat:false,
        exec:function(){
            console.log("Hello World");
        }
    });
    //if you want your entire code to be one file else add the next line in a new file.
    //combinator.listen();
```

You can save `my_combinator.js` or you can add the next line right after you register keys if you plan on placing this file some where in the body and not the head. If you want to place all your registered combinators in the head then create a new file called `init_combinator.js` and add

```js
combinator.listen();
```

That's it!