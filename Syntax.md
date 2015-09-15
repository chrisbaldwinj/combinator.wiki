#Syntax


<a name="register"></a>
**combinator.register(combinator,properties);**

`combinator` 

type: string

A combinator can be up to four keys, sense JavaScript can only handle the results of four keys pressed simultaneously. A combinator can only be a string and must be separated by a `+` sign. 

Example: `"ctrl+b"`

`properties`

type: object
A set of key/value pairs that configures the combinator. All settings are optional except for `exec` which needs to run on the execution of a combinator pressed.


**NOTE:**
   The following combinators **WILL NOT** work to be overwritten, this is due to Chrome4 making it so you can not overwrite these so we decided to not allow any browser to use these to create formal cross browser compatibility. Please read further here https://groups.google.com/a/chromium.org/forum/?fromgroups=#!topic/chromium-bugs/Ntc1byZXHfU

  Follow combinators will throw a new error.
  ["ctrl+n", "ctrl+shift+n", "ctrl+t", "ctrl+shift+t", "ctrl+w", "ctrl+shift+w"];
  <kbd>ctrl</kbd> + <kbd>n</kbd>
  <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>n</kbd>
  <kbd>ctrl</kbd> + <kbd>t</kbd>
  <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>t</kbd>
  <kbd>ctrl</kbd> + <kbd>w</kbd>
  <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>
****

#Properties of Register

`title`

type: string

default:null

Used for later versions. Optional parameter


`repeat`

type:boolean

default: true

This is to tell combinator weather to repeat the combinator being pressed or not. For instance pressed <kbd>ctrl+z</kbd> in a word document and not releasing will continue to undo any text. Now if we set `repeat` to true the combinator will run once, and then if the user lifts their finger and press the combinator again it will run once more.



`input`

type:boolean

default:true

This is to tell combinator weather or not the combinators should work inside of `inputs`, `textareas`, or any true `contenteditable` elements. Default is true so it will work in all.

`once`

type:boolean

default:false

This is to tell combinator weather or not to run more than once. Once it is executed it will not ever run again until the page is refreshed or the combinator is reset.

`ignoreClass`

type:string

default:null

This is a string of class(es) separated by a space to tell combinator where to ignore the combinators. For example.

`ignoreClass:"ignore-halt ignore"`

```html
   <div class="ignore-halt" contenteditable></div>
   <input type="text" class="ignore">
   <textarea></textarea>
```

Combinator will not work in the `contenteditable` div nor the `input` with a class of `ignore` but it will work inside the textarea.


`exec`

type:function

The `exec` property of `register` is the callback to execute once a command is pressed. One argument is passed to this function which is a sequence function.

`exec:sequence(key,callback[,target])`

type:function

`key`

type: string

`callback`

type:function

`target`

type:node

default: `document`


Sequence is a new listener waiting for a single key to be pressed. It has three arguments to pass.

Example:

```js
exec:function(seq) {
   seq("a",function(e){
       console.log(e.which);
   },document);
}
```
Inside the `sequence` function we pass `e` that is the event of `keydown`. This is useful to grab data from the `event`.

****

<a name="reset"></a>
**combinator.reset(combinator);**

`combinator` 

type: string

A combinator can be up to four keys, sense JavaScript can only handle the results of four keys pressed simultaneously. A combinator can only be a string and must be separated by a `+` sign. 


This will return false if a combinator does not exist. This resets the action of `executed` and `called`.


****

<a name="record"></a>
**combinator.record(callback[,target]);**

`callback`

type: function

The callback is a function that runs on every `keydown` event.

`target`

type: Node

default: `document`

The target must be a node. This node will be where the events are being listened to.


This function is useful for testing to reset or to do more than what `combinator` can do.
\*Note record returns an object to stop the record action. So save this in a variable for later.

****

<a name="release"></a>
**combinator.release(combinator);**

`combinator` 

type: string

A combinator can be up to four keys, sense JavaScript can only handle the results of four keys pressed simultaneously. A combinator can only be a string and must be separated by a `+` sign. 

To overwrite any combinators you must first release them. We made this so that the user did not accidentally overwrite a combinator.


****

<a name="listen"></a>
**combinator.listen([target]);**

`target` 

type: Node

default: `document`

Change `target` if you don't want to listen to the entire document of the page.

Listen is the `init` of combinator. Combinator will not start until you tell it to listen.


****

<a name="trigger"></a>
**combinator.trigger(combinator);**

`combinator`

type:string

A combinator can be up to four keys, sense JavaScript can only handle the results of four keys pressed simultaneously. A combinator can only be a string and must be separated by a `+` sign. 

The trigger function will trigger the `exec` function of any combinator without having to press the set combinator action.

****

<a name="fetch"></a>
**combinator.fetch(combinator);**

`combinator`

type:string


A combinator can be up to four keys, sense JavaScript can only handle the results of four keys pressed simultaneously. A combinator can only be a string and must be separated by a `+` sign. 


Fetch makes it easier for you to get the combinator that you were looking for. Combinator automatically lower cases any combinators so sometimes you may look for `CTRL+B` yet it's `ctrl+b`.

