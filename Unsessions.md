This wiki page is for suggestions for Clojure/conj 2017 "Unsessions". Unsessions give you the opportunity to propose your own topics and find others with similar interests. We'll have several rooms available at the conference hotel on the night of Thursday, October 12.

* When: Thursday, October 12, 7:30-10:30 pm (1-hour slots)
* Where: Baltimore Hilton
* Equipment: Projectors and screens will be available 

| Time | Holiday 4 & 5 | Holiday 6 | Blake |
|--:|:--:|:--:|:--:|
|7:30 pm| [Deps and CLI](#deps) | [Datomic and Data Driven UI](#datomic-ui) | [Open Space: Clojure at work](#work) |
|8:30 pm| [Elements of Abstraction](#elements) | [Statistics, Machine Learning and all things Data Science](#stats) |  [Unrepl](#unrepl) |
|9:30 pm| [Clojure Puzzlers](#puzzlers) | [An Abstraction for API driven Simulation Tests](#simulation) | [Introducing Toccata](#toccata)  |
---










## Proposals

<a name="elements"/>

### Elements of Abstraction

* **Hosted by:** Zach Tellman
* **Description:** A free-form discussion of the ideas covered in the recent talk *[On Abstraction](https://www.youtube.com/watch?v=x9pxbnFC4aQ)*, or any other topics in *[Elements of Clojure](http://elementsofclojure.com/)*.  
* **Interest:** Devin Walters, Shaun Lebron, Chris McFarlen, Aaron Brooks, Jim Duey, Bret Young, Shaun Mahood, Matthew Maravillas, Larry Staton Jr., Paul Bostrom, Angus Fletcher, Renzo Borgatti, Egg Syntax, Amar Mehta, Tiago Luchini, Alan Thompson, Bryan Bates, Rafael Ferreira, Colin Kahn, John Szakmeister, Juraj Martinka, Mike Miller

<a name="toccata"/>

### Introducing Toccata

* **Hosted by:** Jim Duey
* **Description:** An introduction to Toccata, a Clojure-inspired language that compiles to C. *[(github repo)](https://github.com/Toccata-Lang/toccata)*. 
* **Interest:** Zach Tellman, Bret Young, Larry Staton Jr., Angus Fletcher, Renzo Borgatti, Nicola Mometto, Amar Mehta, Alan Thompson, Bryan Bates, John Szakmeister, Mike Miller

<a name="work"/>

### Open Space: Clojure at work

* **Hosted by:** Eric Normand
* **Description:** Join us to answer the question: *How can we get Clojure projects approved at work?*
* **Interest:** Burin Choomnuan, Tiago Luchini, Jeff Terrell, Colin Kahn, David Hodge

<a name="puzzlers"/>

### Clojure Puzzlers

* **Hosted by:** Renzo Borgatti
* **Description:** I'd like to show you my expanding collection of surprising Clojure snippets. They range from unbelievable to jaw-dropping and always offer a chance to learn something new. They come in part from writing a [book](https://www.manning.com/books/clojure-standard-library) on the standard library and daily job. It's going to be fun and even if you are a seasoned veteran, I promise you'll be disturbed. I'm going to present 8 Clojure puzzles: guess the right answer and win a t-shirt!
* **Interest:** Nicola Mometto, Egg Syntax, Amar Mehta, Alan Thompson, Matthew Maravillas, Colin Kahn, John Szakmeister, Juraj Martinka

<a name="stats"/>

### Statistics, Machine Learning and all things Data Science

* **Hosted by:** Michael Lindon
* **Description:** Before R, XLisp-Stat was in the running to become the lingua-france of computational statistics. I personlly know many who really preferred Xlisp-stat, but reluctantly switched to R as the R community grew. What can be learned from the history of Xlisp-stat? See ["On abandoning xlisp-stat"](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjbnOW0vMPWAhUFJCYKHW7dA6EQFggoMAA&url=https%3A%2F%2Fwww.jstatsoft.org%2Farticle%2Fview%2Fv013i07%2Fv13i07.pdf&usg=AFQjCNHGNyw4fdaH_k2YIn-EJ8uGXCWAng), also
[lisp-stat to java to R](https://www.jstatsoft.org/index.php/jss/article/view/v013i04/v13i04.pdf) and [Back to the Future: Lisp as a base for statistical computing](https://www.stat.auckland.ac.nz/~ihaka/downloads/Compstat-2008.pdf). There is certainly interest in doing statistical (or ML) computations in lisp, so how do we make that happen and how can we avoid making the same mistakes with Clojure? This unsession should be a discussion of the state of Statistics/Machine-Learning/Data-Science within Clojure. What should be done in order for the statistics ∩ clojure community to grow, and what features do we miss from other languages? This unsession is hopefully a chance for those using clojure for statistics, machine learning, data science and analytics to network, discuss collaborations and coordinate efforts.
* **Interest:** Carin Meier, Bill Piel, Bret Young, Bryan Bates, Toshiki Takeuchi

<a name="datomic-ui"/>

### Datomic and Data Driven UI

* **Hosted by:** Dustin Getz
* **Description:** To make an application data driven, first we need to understand the type of accidental complexity we find in our apps, and how our data layer choices influence it. Datomic solves many common accidental complexities and lets us climb the ladder of abstraction a few rungs higher. http://hyperfiddle.net is a Datomic experiment. We’re all going to be tired by the end of the day, so I will use fun demos to drive a conversation about what it is about Datomic that makes this possible and why it wasn’t possible before.
* **Interest:** Bret Young, Bryan Bates, Rafael Ferreira

<a name="simulation"/>

### An Abstraction for API driven Simulation Tests

* **Hosted by:** Srihari Sriraman
* **Description:** Simulation tests are great, but they can be difficult to maintain, or tweak. Targeting the scenarios towards important aspects of the system can be incredibly tasking, especially if we're unsure what the important parts of the system are. I believe we have built a solid, and descriptive abstraction around API flows, to specify what to test, what API flows we care about testing, and how to report the results. I'll quickly go over the abstraction, and share a couple of novel ideas underneath as starters to a discussion around how we can write simulation tests better.
* **Interest:** Ravi Chandra, Shaaz Ahmed 

<a name="deps"/>

### Deps and CLI

* **Hosted by:** Alex Miller
* **Description:** An overview and update on the new tools.deps.alpha library (a library for building classpaths) and CLI scripts for Clojure. Also see: [Deps and CLI Guide](https://clojure.org/guides/deps_and_cli).
* **Interest:** Christophe Grand, Adam Frey, Larry Staton Jr., Aaron Brooks

<a name="unrepl">

### unREPL:

* **Hosted by:** Christophe Grand
* **Description:** a quick presentation of unrepl and an open-discussion about rich repl interactions and associated tooling in general. See: [Unrepl](https://github.com/Unrepl/unrepl) and [Unravel](https://github.com/Unrepl/unravel)
* **Interest:** Larry Staton Jr., Adam Frey, John Szakmeister