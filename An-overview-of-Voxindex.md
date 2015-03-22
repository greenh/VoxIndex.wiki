### The Problem

VoxIndex is an experiment, an initial essay into solving what I view as a rather interesting problem. 

To illustrate the problem, here's a couple of situations, both of which I've actually experienced.

* Suppose I'm taking an advanced math or theoretical computer science course. These tend to involve doing lots of proofs, which in turn involve building on various definitions, theorems, lemmas, and corollaries, and require understanding of how to apply all of the above, which is generally taught through example proofs. The good news is that my textbook presents all the parts and pieces and concepts and methodologies I need for the purpose. Consequently, when I'm doing a proof and I need some information about any of these concepts, I can look them up in my textbook.

* Suppose I'm doing the computer-programming thing. Writing a program involves building on top of lower-level functions provided by programming languages or libraries.  It frequently happens that I need to know little details about what elements of these libraries or functions or languages do. The good news here is that I've generally got bales of documentation that minutely describes all of these things. Consequently, when I'm programming and need to know the details, I can just look it up.

Well, gee, the information I need is out there, and I know how to get to it; so what's the problem? 
The problem is that the process of looking things up is _expensive_. 

For example, suppose I want to look up a Java method in the standard Java JDK Javadoc. I need to load the appropriate Javadoc page in a browser; laboriously scroll through an alphabetical list of about 3000 Java classes; click on the one specific class I want, to get the class's page loaded in the browser; and scroll down through the methods until I get the method I'm looking for. 

Similarly, to look up some artifact in a textbook, I need to find the textbook, open it up, consult the index or table of contents, and page through its references (furiously flipping pages to get to the one I need) until I find the entry I want. Artifacts with identifying numbers help, a little: knowing that I want "Theorem 2.3", for example, is nice, because at least I expect that I can limit my looking-up to Chapter 2, somewhere between any theorems 2.2 and 2.4; but I'm still limited by my page-turning speed. 

Or, another case (which we don't propose to solve here, but it's related): have you ever had to get to a file on your computer that's buried down in a dozen layers of directories? You know just where it is. But if you're starting from the root directory using a conventional file explorer or chooser dialog, it does take a while to get there, doesn't it?

Now, none of these are life-threatening when encountered on an occasional basis. However, I find myself doing them a _lot_---and marveling at just how much time I'm spending just "looking up" stuff. It adds up!

There's a nastier problem, though, which has at times nearly driven me to distraction.

My experience is that doing proofs and programming are alike in an interesting way: they both consist of building some construct based on a lot of smaller pieces, and a correct outcome depends on getting the details of all those small pieces right. Creating that construct is often a mentally demanding process that relies on establishing a complex mental context---a "train of thought", if you like. 

But that context, that train of thought, is extremely fragile. My mental resources are modest and limited, and their contents are volatile. When I need to look something up, if the act of doing the looking-up involves more than trivial mental engagement, my train of thought is toast, gone, fizzled, evaporated. To be sure, I can usually manage to recreate the train of thought, sooner or later; but that's always a frustrating, time-consuming, exquisitely painful process.

Have you ever gone to the effort of looking something up, but when you find it, you can't remember why it was you wanted to look it up? Yeesh.

So, there's the problem we want to solve: how can we make the lookup process occur rapidly and with minimal mental engagement? That's what VoxIndex is all about.

***

As an aside, it's worth contrasting this business of "lookup" with the related concept of search. I'd expect that everyone reading this is familiar with the problem of search; it's what Google or Baidu or Bing does for a living. A search service is just what you want when you're looking for something online: you believe the answer's out there somewhere, and you know more or less what you want---but you _don't_ know where the answer is. So, you type or speak a few terms, hit the search button, and then start wading through the millions of results the search engine coughs up. And indeed, having a lot of results is often a very good thing, because you don't necessarily know a priori which result is going to provide an answer, or one that you can understand or trust. 

But if you already know where the answer is and just need to get there, search is a pretty blunt tool. 

***

### VoxIndex as a solution

Here's the idea behind VoxIndex: it mechanizes information lookup driven by _speech_. Experience suggests that even in the throes of deep concentration, it's not much of a distraction to verbally articulate a request to look something up (there's probably some deep result relating to the brain's wiring that supports this, but I'll leave that to the neurologists). 

At some suitably high level, VoxIndex takes the form of an app that spends its time waiting around for something to be said. When it detects some signal that might plausibly be speech, it runs it through a speech recognizer. If the results are intelligible, it then acts on the recognized speech. This is, by now, a fairly familiar pattern---think Siri or any of its vast multitude of cousins, for example. 

Having mentioned Siri, I have to add that, relatively speaking, VoxIndex is pretty crude. It does speech recognition on the basis of simple grammars, and makes use of a limited form of context to simplify things. Ideally, I'd like to be able to say "Look up add in ArrayList in java" or "Look in java 1.7, then find the add method in the ArrayList class" (or any of a few zillion variations) and expect VoxIndex to parse the request and proceed accordingly; but we ain't there yet.

Instead, getting to the `add` method in Java's `ArrayList` class would go something like this:

* Start by saying, "open java" (a default Javadoc tree) or "open java 1.7" (to be more specific). This gives me the root Javadoc page. 

* Next, say: "array list" or "class array list". This brings up the `ArrayList` class's page. Note that this lookup occurs _in the context of_ the particular Java tree we opened in the first step.

* Then, say, "add" or "member add" or "method add", and that gets me a view of the first of the four variations on the `add` method. Again, this occurs in context---"add" refers to `ArrayList.add`, and not any other class's method of a similar name.

Thus, the speech targets VoxIndex recognizes are short phrases that denote specific documents or locations in documents. In the obvious case, such a target resolves into a URL. Having the URL in hand, it's then merely a matter of retrieving content at that URL and displaying it for the user's edification. 

Alternatively, we can think of resolving a target into a URI that denotes a location in a PDF or similar document. 

Alternatively, VoxIndex can even help out if all you have is a physical, dead-tree version of a document. For example, if I could say "definition of compactness" and get back a snappy response of "page 73", it surely beats having to having to do the index-surfing and page-flipping that conventional lookup entails. (And we can think about other applications, too, like: in your favorite grocery store, you might ask, "where are the raisins?" and get back "On aisle 4 near the back".)

It's worth noting that the lookup process doesn't always result in a unique outcome. Overloaded methods, for example, give rise to multiple results, as do index entries that point to multiple locations (the entry for 'ignore' in the CSS 2.1 spec has 17 entries, for example). In such a case, VoxIndex simply returns _all_ of the results, and makes it fast and easy for the user to page through them.


### Chickens and eggs

VoxIndex does have its limitations (aside from those inherent in the, um, highly probabilistic nature of the speech recognition process). In particular, it requires that items that can be looked up be known in advance. Like, if I ask it to look up a particular Java method, it's _not_ going to go wandering about the web looking for a Javadoc tree and parsing it to find what it thinks I'm after! Instead, it requires that some particular Javadoc tree has _previously_ been scraped for its information content, and appropriately formatted and stuffed into a database on a VoxIndex server. Thus, if at any point in time I should ask to do a lookup in "java", the meaning of the term "java" is uniquely determined (but, of course, this doesn't preclude _also_ having "java 1.7", "java 1.8", "newest java", etc).

Obviously, this limits what one can ask VoxIndex to look up, and engenders a nasty question: so where exactly _does_ the content come from? This is a question with two answers.

On one hand, there's the cope-with-the-past answer. It's not pretty, and it effectively involves custom efforts to recover appropriate information from existing sources. For something like Javadoc, it's a page-scraping program that works through a tree of Javadoc HTML pages and condenses what it finds into a single document which can be imported into the database. Such a scraper is no joy (if not difficult) to write. 

But at least the cost of such a scraper can be amortized across all Javadoc trees. That's a lot better than the alternative, which is essentially a custom, one-off, hand-constructed document containing the necessary information. Been there, done that... and you've got to be really desperate to want to do it.

On the other hand, there's a plan-for-the-future answer, too, and fortunately, it's _much_ better. The idea is
simple enough: when you generate a new version of some source document, generate VoxIndex index material, too! 

For example, we can envision a version of the `javadoc` program that's been augmented to generate VoxIndex content. Thus, when you run the `javadoc` program to generate a new documentation tree, it generates the VoxIndex content as part of its exertions. After all, the `javadoc` program has all the possible information about the source tree's content, so it's primarily just a matter of generating another document in a prescribed form.

Likewise for source material in general. Writing a document? Most document preparation programs know how to generate indexes and tables of contents and suchlike already, so it doesn't seem to be too much of leap to expect that they could be augmented to cough up VoxIndex-ready content, too. 

 
### Current status

The good news: it is real. The current implementation consists of a back end based on Jetty, with MongoDB as its persistent store, built atop the Windows system's native speech recognizer. It provides a front end for Android (aimed at tablets), and another that's browser-based (the Android front end is functionally far more capable, as Android isn't hobbled by the limitations imposed by browsers). And it really works!

The not-so-good new: it's not ready for prime time. It is useable (and has even been demonstrated) on my personal systems. But while the major functional pieces are all in place, there's a bunch of loose ends that would need to be dealt with before making it generally accessible. 


