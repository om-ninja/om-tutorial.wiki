> Note: this tutorial draws heavily from the [Basic Tutorial for Om](https://github.com/omcljs/om/wiki/Basic-Tutorial) written by David Nolen, but goes much slower and uses Sablono rather than `om.dom`.

This tutorial assumes some basic familiarity with Clojure or Clojurescript. If you are unfamiliar, spend some time with the resources in [Getting Started with Clojurescript](https://github.com/prabhasp/om-tutorial/wiki/0:-Getting-Started-with-Clojurescript) first.

Finally, a suggestion: re-type everything you see on this screen verbatim in your own files. Copy and pasting is easy, but typing all of it yourself helps you learn it so much faster. (Trust me, I have learned the hard way.)

----


## Setup

To get started, fork this github repository to your own account.

Install [Leiningen](http://leiningen.org). Then
navigate in a terminal to the directory where you would like the tutorial
and run the following command (replacing YOUR-USERNAME appropriately):

```
git clone https://github.com/YOUR-USERNAME/om-sablono-tutorial.git
```

This will set up a repository so you can follow along with this tutorial. Feel free to commit changes to this github repository to track progress.

The repository has been set up to use  [Figwheel](https://github.com/bhauman/lein-figwheel) to
easily get an interactive environment for ClojureScript and Om. Figwheel will (1) automatically compile and reload your ClojureScript and CSS in
  the browser as soon as you save the file, without refreshing (!!), and (2) connects the browser to a REPL so you can try expressions and manipulate your running app.

Okay, now, `cd` into the directory you just set up, and run the following command:

```
lein figwheel
```

This will start auto building the ClojureScript project. The first build
will take a few seconds. Once the build has succeeded
open [localhost:3449](http://localhost:3449/) in your favorite
browser (we recommend Google Chrome as it has excellent support for
source maps). You should see an `h1` tag with the text content `Hello
World!` in it.

## Ch ch ch changes

Open `src/om_tut/core.cljs` in your preferred editor. Change the
`:text` value of `app-state` to be something else other than `Hello
World!`. Save the file. Refresh your browser and you should see the
new contents. The reason we need to refresh the browser is because
`app-state` is defined with `defonce`. This is meant to prevent each
reload from resetting the state.

That's pretty boring isn't it? Let's do some live coding instead.
Arrange your windows so that you can see both the Chrome window
and your source code at the same time.

Now change `:h1` to `:p` and watch the browser window. It should
change without the need for reloading. This changed the behavior of
the code without affecting `app-state`. To edit `app-state` you can
either refresh the browser to reset it, or manipulate it directly from
the browser-connected-REPL. In the same terminal window where you
entered `lein figwheel` you should see a REPL. If you don't, try
refreshing your browser window. An easy way to try the REPL is:

```clj
ClojureScript:cljs.user> (js/alert "Am I connected?")
```

You should see the alert in your browser. After you click "Ok" in the
browser, the expression should return `nil` in the REPL. If you see
exceptions and error messages, please troubleshoot Figwheel's Browser
REPL before proceeding. If everything is working move from the generic
`cljs.user` namespace to `om-tut.core` (where all our code lives) and
then change the state:

```clj
ClojureScript:cljs.user=> (in-ns 'om-tut.core)
om-tut.core
ClojureScript:om-tut.core=> (swap! app-state assoc :text "Do it live!")
```

Change the `:p` to `:h2` before we proceed.

## Om basics

In Om the application state is held in an `atom`, the one reference
type built into ClojureScript. If you change the value of the atom via
`swap!` or `reset!` this will always trigger a re-render of any Om
roots attached to it (we'll explain this in a second). You can think
of this atom as the database of your client side
application. Everything in the atom should be an associative data
structure - either a ClojureScript map or indexed sequential data
structure such as a vector (but not a set). This means you should
never put lists or lazy sequences into the application state. It's
particularly easy to forget this when updating indexed sequences in
the application state.

### om/root and components

`om.core/root` (which is aliased to `om/root` here), establishes an
Om rendering loop on a specific element in the DOM. The `hello-component` and `om/root`
expressions in the tutorial at this point should look like this:

```clj
(defn hello-component
  [data owner]
  (om/component
   (html [:h2 (:text data)])))

(om/root hello-component
         app-state
         {:target (. js/document (getElementById "app"))})
```

`om/root` and `hello-component` are both idempotent; that is, it's safe to evaluate them multiple times (that is why we don't need `defonce`).
`om/root` takes three
arguments. The first argument (`hello-component`) is a function that takes the application
state data and the backing React component, here called `owner`. This
function must return an Om component. The
second argument is the application state atom. The third argument
is a map; it must contain a `:target` DOM node key value pair. It also
takes other interesting options which will be covered later.

There can be multiple roots. Edit `resources/public/index.html`, replace `<div
id="app"><h2>Figwheel..</h2><p>Checkout..</p></div>` with the following:

```html
<div id="app0"></div>
<div id="app1"></div>
```

You need to refresh the browser after changing `resources/public/index.html`
since Figwheel doesn't handle HTML reloading. And edit
`src/om_tut/core.cljs` replacing the `om/root` expression
with the following:

```clj
(om/root hello-component
         app-state
         {:target (. js/document (getElementById "app0"))})
```

Refresh your browser. You should see just one `h2` tag on the
page. Now create a second `om/root` expression and edit the second
one to look like the following:

```clj
(om/root hello-component
         app-state
         {:target (. js/document (getElementById "app1"))}) ;; <-- "app0" to "app1"
```

You should see the second `h2` tag magically appear after saving.

Evaluate this in the REPL:

```clj
ClojureScript:om-tut.core=> (swap! app-state assoc :text "Multiple roots!")
```

You should see both `h2` tags update on the fly. Multiple roots are
fully supported and synchronized to render on the same
`requestAnimationFrame`.

Before proceeding remove the `<div id="app1"></div>` from
`resources/public/index.html` and remove the second `om/root`
expression. Save and refresh the browser.

## Rendering a list of things

Change the `app-state` expression to the following and refresh the browser:

```clj
(defonce app-state (atom {:list ["Lion" "Zebra" "Buffalo" "Antelope"]}))
```

Change the `hello-component` expression to the following, change the `om/root`
expression to render the new `animals-view`  and save. Don't bother refreshing,
[John McCarthy](http://library.stanford.edu/collections/john-mccarthy-papers-0)
would be pissed! You should see a list of animals now.

```clj
(defn animals-view
  [data owner]
  (om/component
   (html
    [:ul
     (for [animal (:list data)]
       [:li animal])])))

(om/root animals-view
         app-state
         {:target (. js/document (getElementById "app0"))})
```

You might have noticed that we are rendering html by using clojure
lists that are converted over to react-friendly html by the `html`
function. The `html` function (from [sablono](https://github.com/r0man/sablono/), in turn inspired by
[hiccup](https://github.com/weavejester/hiccup/)) allows us
to convert clojure data structures to html. Once you get a hang of it,
the conversions are pretty intuitive. When you start a hiccup vector
with a keyword, that keyword becomes an element. If there is a map
that follows the keyword, those become attributes of that elements,
and all following elemetns become children in the DOM.
It is almost easier seen than explained. For example:

```
[:div {:class "parent"}
 [:span "bar"]))]]
```
turns into
```
<div class="parent">
   <span> bar </span>
</div>
```

Change your compoment to the following and hit save:
```clj
(defn animals-view
  [data owner]
  (om/component
   (html
    [:ul {:class "animals"}
     (map (fn [animal] [:li animal]) (:list data))]))))
```

We have made two small changes. We changed the `for` expression to
an equivalent `map` expression, and added the `{:class "animals"}`
map to the `ul` element.

If you right click on the list in Google Chrome and select **Inspect
Element** you should see that the `ul` tag in the DOM does indeed have
its CSS class attribute set to "animals".

## Life without a templating language

In Om you have the full power of the ClojureScript language when building
your user interface. At the same time, Om leaves the door open for
alternate syntaxes for describing the DOM if that's your cup of tea.

Let's edit our code so we get zebra striping on the list. Let's add a
helper function `stripe` before `animals-view`:

```clj
(defn stripe [text color]
  [:li {:style {:background-color color}} text])
```

Then change the `animals-view` expression to the following and save:

```clj
(defn animals-view
  [data owner]
  (om/component
   (html
    [:ul {:class "animals"}
     (map stripe (:list data) (cycle ["#ff0" "#fff"]))])))
```

As we can see ClojureScript offers powerful functional tools that put
most templating languages completely to shame. Notice that we used Notice that we used the
multiple list version of multi-argument version of [map](https://clojuredocs.org/clojure.core/map), and check out the documentation
for [cycle](https://clojuredocs.org/clojure.core/cycle) if you hadn't seen
it before.

## To Do To Do

Change `<div id="app0"></div>` to `<div id="todos"></div>`, remove
`stripe` from `src/om_tut/core.cljs` and save.

Change the `om/root` expression to the following, don't save it
yet since we haven't defined `todo-list`.

```clj
(om/root todo-list app-state
  {:target (. js/document (getElementById "todos"))})
```

Let's edit `app-state` so it looks like this:

```clj
(defonce app-state
  (atom
   {:todos
    [{:text "Get started with Om" :done true}
     {:text "Understand sablono" :done true}
     {:text "Become an Om master" :done false}
     {:text "Meditate" :done false}
     {:text "Become a Front-end Ninja" :done false}]}))
```

After `app-state` let's add the following code:

```clj
(defn todo-list [data owner]
  (om/component
   (html
    [:div
     [:h2 "Things to be done"]
     [:ul
      (om/build-all todo-item (:todos data))]])))
```

In order to build an Om component we must use `om/build` for a
single component and `om/build-all` to build many components. In
this case we want to display a list of todos so we want to use
`om/build-all`. `todo-list` returns a `div` with a `h2` and
`ul` tag in it. We want to render several `li` elements,
so we use `build-all` on `todo-item` to accomplish that.

Let's write `todo-item` now and add it after `todo-list`.

```clj
(defn todo-item [todo owner]
  (om/component
   (let [cls (if (:done todo) "done" "")]
     (html
      [:li {:class "todo"}
       [:span {:class cls} (:text todo)]]))))
```

Now save the file and reload the browser. You'll see no changes and
some errors in the the browser console or in the same screen (look for
the yellow message in the bottom). Figwheel refuses to load code that
has warnings. Go to the console:

```
Use of undeclared Var om-tut.core/todo-item at line 26 src/om_tut/core.cljs
```

It warns that `todo-item` is undefined, because it's defined *after* `todo-list`. So lets move it before `todo-list`, and now the warning will be gone, and your todos should render!

Well, they render all the same, don't they? If you inspect element on chrome again, you will see that your "done" todos have an additional class `done`, so lets add some css to style that properly. Add this to
`resources/public/css/style.css`.
```css
.done {
  color: grey;
  text-decoration: line-through;
}
```

After you save you should see that your list of todos renders better, with the done todos with a strikethrough through them and grey.

## Do To Done

Okay, whats next for a todo app? Lets add a way to check off
items that are done! We'll add a button to each todo. Before
we proceed further, think about what that button should do.

```clj
(defn todo-item [todo owner]
  (om/component
   (let [cls (if (:done todo) "done" "")]
     (html
      [:li {:class "todo"}
       [:span {:class cls} (:text todo)]
       [:button {:on-click
                 #(om/transact! todo
                                (fn [todo]
                                  (assoc todo :done true)))}
        "Done"]]))))
```

Save it. You should see `Done` buttons by every todo, and
clicking on the ones that are not done will mark them as done.

Hmm, we should make this a little better, right? We could either get rid of the buttons for items that are done, or make them "not done" buttons instead. Here is a quick possible implementation of that.

```clj
(defn todo-item [todo owner]
  (om/component
   (let [cls (if (:done todo) "done" "")]
     (html
      [:li {:class "todo"}
       [:span {:class cls} (:text todo)]
       [:button {:on-click
                 #(om/transact! todo
                                (fn [todo]
                                  (update todo :done not)))}
        (if (:done todo) "Not Done" "Done")]]))))
```



## Adding todos
Okay, now that we've done that, we should probably add a way
to add todos, right? Lets add that in! So we'll need a text input field.
When the enter key is pressed, we will modify the `:todos` part of our
state to have a new todo that is not completed yet.

Lets start by adding a helper function that will help us modify the
`:todos` part of the data structure. If we get some text, what do we
do to todos?


```clj
(defn add-todo [text todos]
  (conj todos {:text text :done false}))
```

Okay, then in `todos-list`, we need to add an input. To isolate the
implementation, we can even separate out our input into a separate component.
Lets call it the `todo-component`. Then `todos-list` would change to the
following:

```clj
(defn todo-list [data owner]
  (om/component
   (html
    [:div
     [:h2 "Things to be done"]
     [:ul (om/build-all todo-item (:todos data))]
     (om/build todo-adder (:todos data))])))
```

And finally, here is `todo-adder`.
```clj
(defn todo-adder [todos owner]
  (om/component
   (html
    [:input
     {:type "text"
      :placeholder "What needs doing?"
      :on-key-up (fn [event]
                   (let [input (.-target event)]
                     (when (= 13 (.-keyCode event)) ;; ENTER
                       (om/transact! todos
                                     (partial add-todo (.-value input)))
                       (set! (.-value input) ""))))}])))
```
A few things of note:
 * `(partial add-todo text)` is equivalent to `(fn [todos] (add-todo text todos))`. We are creating a new closure based on the partial evaluation of some of the functions here.
 * `(.-target event)` is javascript interop, for `event.target` in javascript. The same with `.-value`. Have a look at [clojurescript translations from javascript](https://himera.herokuapp.com/index.html)
 * We use `set!` here to clear the input field. Once you get more familiar with Om, you realize that this is not quite the Om way of doing things. The pattern in Om is: calculate a view (html markup, DOM) from some set of data, and on events (such as hitting enter, clicking a button), update the data. Then Om and React make sure of keeping the view/DOM/markup up to date based on the data for you. Here, on an event, we are both updating the data (`om/transact! ...`) but also modifying DOM elements by setting the value of the input to empty. In a future tutorial, we will see how to use local state so we are back to the Om model of changing data on events.

## Localstorage
Alright. That was quite a bit, but whatever right. Hopefully you're getting a hang of things.

This set of tutorials if for clojurescript, so we're not really going to venture into server land, but why don't we at least make sure the todos we entered stick around by using HTML5 localstorage? Hopefully you've heard of localstorage; its an API that the browsers provide to store data locally. I know I'd always heard of it, and always wondered how hard it was to use, but not really gotten around to use it (sounds a bit hard, no?). Turns out it is a really painless integration given our architecture.

We'll use alandipert's [storage-atom library](https://github.com/alandipert/storage-atom) to do this. Go ahead and read the documentation for storage-atom, and think about how we are going to integrate this. I'll wait!

All done?
Well, so should be pretty easy to integrate things, shouldn't it? Add `[alandipert/storage-atom "1.2.4"]` to the dependencies in `project.clj`. Then, pull in the `loal-storage` function in our namespace by adding `[alandipert.storage-atom :refer [local-storage]]` to `:require`, and then change the `app-state` definition to the following:

```clj
(defonce app-state
  (local-storage
   (atom
    {:todos
     [{:text "Get started with Om" :done true}
      {:text "Understand sablono" :done true}
      {:text "Become an Om master" :done false}
      {:text "Meditate" :done false}
      {:text "Become a Front-end Ninja" :done false}]})
   :todos-app-state))
```

Finally, given that we have changed dependencies, we will need to reload figwheel and refresh the browser.
To get the full effect, I would recommend opening two browsers here loaded with your todos app here. Go ahead, make some modifications in one of the browsers. You should see the other one update. Pretty cool, eh?

So, there you have it, a barebones todo implementation in less than 60 lines of code, most of which was html markup. Cool stuff, or what?