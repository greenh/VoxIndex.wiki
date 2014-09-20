VoxIndex is an experiment, an initial essay into solving what I view as a rather novel problem. 

To illustrate the problem, here's a couple of situations --- use cases, if you like.

* Suppose I'm taking an advanced math or theoretical computer science course. These tend to involve doing lots of proofs, which in turn involve building on various definitions, theorems, lemmas, and corollaries, and require understanding of how to apply all of the above, which is generally taught through example proofs. The good news is that my textbook presents all the parts and pieces and concepts and methodologies I need for the purpose. Consequently, when I'm doing a proof and I need some information about any of these concepts, I can look them up in my textbook.

* Suppose I'm doing the computer-programming thing. Writing a program involves building on top of lower-level functions provided by programming languages or libraries.  It frequently happens that I need to know little details about what these the libraries or functions or languages do. The good news here is that I've generally got bales of documentation that minutely describes all of these things. Consequently, when I'm programming and need to know the details, I can just look it up.

Well, gee, the information I need is out there, and I know how to get to it; so what's the problem? 
The problem is that the process of looking things up is expensive. 

To look up a Java method in the standard Java JDK, for example, I need to load the appropriate Javadoc page in a browser, laboriously scroll through an alphabetical list of several thousand Java classes, click on the one specific class I want, scroll down through the methods until I get the one I'm looking for. To get to some artifact in my textbook, I might need to consult the index or table of contents, and page through its references (turning pages until I get to the right page!) until I find the one I want. Artifacts with identifying numbers help, a little: knowing that I want "Theorem 2.3", for example, is nice, because at least I expect that I can limit my looking-up to Chapter 2, somewhere between any theorems 2.2 and 2.4; but I'm still limited by my page-turning speed.

Have you ever had to get to a file on your computer that's buried down in a dozen layers of directories? You know just where it is. But if you're starting from the root directory using a conventional file chooser dialog, it does take a while to get there, no?

Now, none of these are life-threatening when encountered on an occasional basis. However, I find myself doing them a lot---and marveling at just how much time I'm spending just "looking up" stuff. It all adds up.
There's a nastier problem, though, which has at times nearly driven me to distraction.

My experience is that doing proofs and programming are alike in an interesting way: they both consist of building some construct based on a lot of smaller pieces, and a correct outcome depends on getting the details of all those small pieces right. Creating that construct is often a mentally demanding process that relies on establishing a complex mental context---a "train of thought", if you like. 

But that context, that train of thought, is extremely fragile. My mental resources are modest and limited, and their contents are volatile. When I need to look something up, if the act of doing the looking-up involves more than trivial mental engagement, my train of thought is toast, gone, fizzled, evaporated. To be sure, I can usually manage to recreate the train of thought, sooner or later; but that's always a frustrating, time-consuming, exquisitely painful process.
So, how can we make the lookup process occur rapidly and with minimal mental engagement? That is what VoxIndex is all about.

It's worth contrasting this business of "lookup" with a few related concepts.

I expect that everyone reading this is familiar with the problem of search. This is what Google or Baidu or Bing does for a living. A search service is just what you want when you're looking for something online, you believe the answer's out there somewhere, and you know more or less what you want---but you _don't_ know where the answer is at. So, you type or speak a few terms, hit the search button, and then start wading through the millions of results the search engine coughs up. And indeed, having a lot of results is often a very good thing, because you don't necessarily know a priori which result is going to provide an answer, or one that you can understand or trust. But that hardly gets you the exact spot where you know your answer lies!

Bookmarks are another somewhat-related technology: we record the locations of relevant web artifacts so we can get to them easily. Are they an answer? Bookmarks are OK when you're dealing with a small number of frequently-accessed points of interest, but as a lookup technology it doesn't scale. Consider that a conventional Javadoc presentation includes a list of links---bookmarks, in effect---for each class; but having to scroll through that list looking for a specific class is a big part of the problem.

So, here's the idea behind VoxIndex: we do information lookup driven by speech. Experience suggests that even in the throes of deep concentration, it's not much of a distraction to verbally articulate a request to look something up (there's probably some deep result relating to the brain's wiring that supports this, but I'll leave that to the neurologists). 

Now, suppose one happens to have an app that spends its time waiting around for something to be said. When it detects some signal that might plausibly be speech, it runs it through a speech recognizer. If the results are intelligible, it then acts on the recognized speech. This is, by now, a fairly familiar pattern---think Siri or any of her vast multitude of cousins, for example. 

Most of the speech targets VoxIndex recognizes are short phrases that denote specific documents or locations in documents. For most purposes, such a target resolves into a URL. Having the URL in hand, it's then merely a matter of retrieving content at that URL and displaying it for the user's edification.

