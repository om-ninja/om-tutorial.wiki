> Note: this tutorial attempts to showcase the same concepts in Om shown in [Basic Tutorial for Om](https://github.com/omcljs/om/wiki/Basic-Tutorial) (written by David Nolen). It was written to use sablono, which I like better than om.dom, and goes much slower than the Basic Tutorial. It is aimed for someone who are just beginning with Clojurescript and Om, and who want a gentle ramp up.

This tutorial does, however, assume basic familiarity with Clojure or ClojureScript. If you are not familiar with them, we recommend going through the
[ClojureScript tutorial for Light Table](http://github.com/swannodette/lt-cljs-tutorial)
first. We will use
[Figwheel](https://github.com/bhauman/lein-figwheel) to
easily get an interactive environment for ClojureScript and Om.
Figwheel does two things:

- It automatically compiles and reloads your ClojureScript and CSS in
  the browser as soon as you save the file, no need to refresh.
- It connects the browser to a REPL so you can try expressions and
  manipulate your running app.

## Setup

To get started, install [Leiningen](http://leiningen.org). Then
navigate in a terminal to the directory where you would like the tutorial
and run the following command:

```
git clone https://github.com/prabhasp/om-sablono-tutorial.git
```

This clones a git repository that has been set up for you to follow the
tutorial. It has very slight modifications from a project you can set up
directly using figwheel
(using  `lein new figwheel om-sablono-tutorial -- --om`), aimed at making
it easier for you to get started. `cd` into it and run the following command:

```
lein figwheel
```

This will start auto building the ClojureScript project. The first build
will take a few seconds. Once the build has succeeded
open [localhost:3449](http://localhost:3449/) in your favorite
browser (we recommend Google Chrome as it has excellent support for
source maps). You should see an `h1` tag with the text content `Hello
World!` in it.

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
function must return an Om component - i.e. a model of the
`om/IRender` interface. The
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
page. Copy and paste the `om/root` expression and edit the second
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
yet since we haven't defined `todos-view`.

```clj
(om/root todos-view app-state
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
(defn todos-view [data owner]
  (om/component
   (html
    [:div
     [:h2 "Things to be done"]
     [:ul
      (om/build-all todo-view (:todos data))]])))
```

In order to build an Om component we must use `om/build` for a
single component and `om/build-all` to build many components. In
this case we want to display a list of todos so we want to use
`om/build-all`. `todos-view` returns a `div` with a `h2` and
`ul` tag in it. We want to render several `li` elements,
so we use `build-all` on `todo-view` to accomplish that.

Let's write `todo-view` now and add it after `todos-view`.

```clj
(defn todo-view [todo owner]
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
Use of undeclared Var om-tut.core/todo-view at line 26 src/om_tut/core.cljs
```

It warns that `todo-view` is undefined, because it's defined *after* `todos-view`. So lets move it before `todos-view`, and now the warning will be gone, and your todos should render!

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
(defn todo-view [todo owner]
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
(defn todo-view [todo owner]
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
to add todos, right? Lets add that in! This time, we'll change
`todos-view`. This one is a bit more complicated, as we'll need to add a text input, as well as a button that uses the value of that text input to modify our `:todos`.

Lets start by adding a text input and a button, but always
adding a fixed todo when we click the button.

We'll first add a function to add a todo to the todos vector.
```clj
(defn add-todo [text todos]
  (conj todos {:text text :done false}))
```
Now we just need to call it when the button is clicked.
```clj
(defn todos-view [data owner]
  (om/component
   (html
    [:div
     [:h2 "Things to be done"]
     [:ul
      (om/build-all todo-view (:todos data))]
     [:input {:type "text"}]
     [:button
      {:on-click
       (fn [event]
         (om/transact! data :todos
                       (fn [todos]
                         (add-todo "Add to dos!" todos))))}
      "Add Task"]])))
```

Okay, now we need the value from the input element. To do this, we need to know which input element we are talking about. Even though the input is right there, in order to access it within the button's `on-click` handler, we'll need to add a way to get the input button. React provides us with an attribute called
`ref` for this purpose (though we could also use vanilla javascript and use an id, if we didn't care as much about modularity).
```clj
(defn todos-view [data owner]
  (om/component
   (html
    [:div
     [:h2 "Things to be done"]
     [:ul
      (om/build-all todo-view (:todos data))]
     [:input {:type "text"
              :ref "todo-input"}]
     [:button
      {:on-click
       (fn [event]
         (let [input (om/get-node owner "todo-input")]
           (om/transact! data :todos
                         (fn [todos]
                           (add-todo (.-value input) todos)))))}
      "Add Task"]])))
```
That works! Lets clean up a couple of things, like adding a placeholder to our input, replacing `(fn [todos] (add-todo (.-value input) todos))` by using [partial](https://clojuredocs.org/clojure.core/partial) `(partial add-todo (.-value input))`, and finally, clearing the input when the button is clicked. We'll use a bit of a non-Om-like solution for this last bit, but we will fix in the next tutorial.

```clj
(defn todos-view [data owner]
  (om/component
   (html
    [:div
     [:h2 "Things to be done"]
     [:ul
      (om/build-all todo-view (:todos data))]
     [:input {:type "text"
              :placeholder "What needs doing?"
              :ref "todo-input"}]
     [:button
      {:on-click
       (fn [event]
         (let [input (om/get-node owner "todo-input")]
           (om/transact! data :todos
                         (partial add-todo (.-value input)))
           (set! (.-value input) "")))}
      "Add Task"]])))
```

And there you go, we've got a basic todo app in 55 lines of code including markup and sample data!


