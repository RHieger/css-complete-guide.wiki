# Definition of Terms Used in Course

This page contains definitions and illustrations useful in understanding the
content of this course. They are entered in the order that they occur in the
lectures contained therein.

### Section 1, Lecture 7: What is REPL?

REPL is an acronym for a tool provided with Node.js, and is best explained in Fig. 1.1 below:  

![Fig. 1.1: Screenshot defining REPL](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/repl.png)  

##### Fig. 1.1: Definition of REPL  

***

### Section 3, Lecture 24: How the Web Works

The diagram in Fig 3.1, below, shows how the web works and a little bit of how Node.js plays into
that paradigm:

![Screenshot from Lecture 24: How the Web Works](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/how-the-web-works.png)

##### Fig. 3.1: How the Web Works

### Section 3, Lecture 24: HTTP and HTTPS Protocols

Once a request is sent from a browser, Fig. 3.2 below shows the protocols that will be used by Node.js to
communicate back and forth between server and browser:

![HTTP and HTTPS Protocols](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/core-http-https.png)

##### Fig. 3.2: HTTP and HTTPS Protocols

### Section 3, Lecture 25: Creating a Node Server

The diagram below in Fig. 3.3 shows some of the more important core modules of Node.js, and highlights
the http and https modules:

![Core Modules: http AND https](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/core-modules-http-https.png)  

##### Fig 3.3: Node.js Core Modules (http and https) 

### Section 3, Lecture 26: The Node Lifecycle &amp; Event Loop  

The diagram below in Fig 3.4 shows the Node.js lifecycle and its event loop that, using a single thread,
combined with OS-level multi-threaded architecture, takes and responds to requests, and also how the
single thread may be terminated:

![Node.js Lifecycle and Event Loop](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/node-life-cycle.png)  

##### Fig. 3.4: Node.js Lifecycle &amp;  Event Loop

### Section 3, Lecture 33: Parsing Request Bodies  

The diagram below in Fig. 3.5 shows the concept of data streams and buffers, which are part and parcel
of the concept of non-blocking input/output operations, which will no doubt be covered later on in
the course:

![Fig. 3.5: Streams & Buffers](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/streams-buffers.png)

##### Fig. 3.5 Streams &amp; Buffers  

### Section 3, Lecture 36: Looking Behind the Scenes  

The diagram below takes a look behind the scenes of fundamental building blocks of the Node.js
paradigm. Revealed in Fig. 3.6 are the single JavaScript thread within which HTTP requests are
made. As illustrated, this is linked to a single event loop within Node.js whose single-threaded
process is devoted to monitoring callback functions that are part of the requests. When a request
is completed, the even loop signals its associated callback to execute the code within its curly
braces (code block). Finally another layer down is the Worker Pool that communicates intimately
with the host operating system to do multi-threaded heavy lifting associated with the file system.

When the worker in a worker pool completes its task, it signals the event loop to run the callback
associated with the data it returns, as shown below:

![The Single Thread, the Event Loop and the Worker Pool](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/single-thread-event-loop-worker-pool.png) 

##### Fig. 3.6: The Single Thread, the Event Loop &amp; the Worker Pool

The diagram below takes a deeper look at the cycle of activities within the Event Loop, itself. This
event loop is the module, you might say, that ensures that I/O operations do not block execution of
code as would typically happen with processor and hardware-intensive file operations. Following from
right to left in Fig. 3.7 is the sequence of operations that take place within less than the blink
of an eye, that is, within milliseconds:

![The Event Loop in Depth](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/event-loop-in-depth.png)  

##### Fig. 3.7: The Event Loop in Depth  

### Section 4, Lecture 42: Installing 3rd Party Packages

The diagram below (Fig 4.1) explains the difference between core modules and third party modules, and
their relationship to NPM (Node Package Manager):

![npm and Packages](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/npm-and-packages.png) 

##### Fig 4.1: npm &amp; Packages  

### Section 4, Lecture 46: Understanding 

In software development, there are three typical kinds of errors that will be encountered:

* **Syntax Error**: This type of error is the most common and results from leaving out punctuation
such as a terminating character on a statement (semicolon in JavaScript), or omission of an important
keyword.

* **Runtime Error**: This type of error shows up at runtime, when it might have been possible to
start an app, but a given user interaction produces an error that breaks the program.

* **Logical Errors**: This is perhaps the most difficult kind of error to fix. With this kind of error,
a program will load and seemingly behave as expected, but then produces completely unexpected output
or results.

The diagram below (Fig. 4.2)delineates these three error types:

![Error Types](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/error-types.png)  

##### Fig. 4.2: Types of Errors

### Section 4, Lecture 54: Wrap-Up

The diagram below (Fig. 4.3) illustrates the Node.js development workflow and also the debugging that
is an inevitable part of any development cycle.

![Summary of Development Workflow](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/summary-of-dev-workflow.png)

##### Fig. 4.3: Summary of Development Workflow

***

### Section 5, Lecture 56: Module Introduction

The diagram below (Fig 5.1) illustrates the key concepts that will be covered in relation to the use
of the third party Node.js module known as Express.js, which is used widely to support the handling
of HTTP requests and routing.

![Fig. 5.1: Express.js Roadmap](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/express.js-roadmap.png)

##### Fig. 5.1: Express.js Roadmap  

### Section 5, Lecture 59: Adding Middleware

The diagram below (Fig. 5.2) illustrates the use of middleware (programmer-defined functions) that
intercept and process requests and return the results back to Express in order to respond to the
HTTP requests encountered by an application.

![Fig. 5.2: Express.js and Middleware](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/Express.js-and-middleware.png)  

##### Fig. 5.2: Express.js and Middleware

### Section 5, Lecture 74: Wrap Up

The diagram below (Fig. 5.3) summarizes the concepts covered in Section V of the course. Many concepts
were covered in this section, culminating with studies of routing controlled by Express.js, serving of
static HTML files and serving of static content such as CSS, JavaScript and image files:

![Fig. 5.3: Summary of Section V Concepts](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/section-v-summary.png)

##### Fig. 5.3: Summary of Section V Concepts

***

Section 6, Lecture 76: Module Introduction:                

The diagram below (Fig. 6.1) summarizes the key concepts covered in Section VI of this course. Most
important, perhaps is the introduction of template engines which help facilitate the creation of
truly dynamic content delivered on HTTP requests. Also covered in an introductory fashion is the
managing and manipulation of data, i.e. data persistence, but at this point, stopping short of any
back-end database:

![Fig. 6.1: Summary of Key Concepts Covered in Section VI.](https://github.com/RHieger/node-js-complete-guide/blob/master/wikiAssets/summary-of-concepts-introduced-in-section-6.png)  

##### Fig. 6.1: Key Concepts Covered in Section VI

     

***

[Return to Wiki Home](https://github.com/RHieger/node-js-complete-guide/wiki)

