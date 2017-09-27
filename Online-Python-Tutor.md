[Online Python Tutor: Embeddable Web-Based Program Visualization for CS Education](http://pgbovine.net/publications/Online-Python-Tutor-web-based-program-visualization_SIGCSE-2013.pdf)

* Can write python programs in web browser
* Step forwards/backwards through execution to view runtime state of data structures
* Used by over 200,000 people
* Being used in CS courses already (Berkeley, MIT, UofWashington, UofWaterloo
* Problem: getting students to understand how source code leads maps to the execution
* Other methods are powerpoint, whiteboards, these are inefficient
* Python is now a preferred language for most intro CS classes for many universities
* Other visualization tools exist (UUhistle and Jype (which seems to be inactive), not web-based, written in Java, need a machine with Java and must be downloaded)
* Main components:
  * Source code
  * Slider bar/indication of current step
  * Panel with global variables and stack frames at current step
  * Visual representations of objects and their pointer references to one another
  * Program output text
  * URL Generation to share the visualization with others
* Backend
  * Executes input program
  * Stops execution after every line and records run time state
  * Trace is an ordered list of execution points that contain information about the state
  * After termination, encodes trace in JSON, serializes python data types into JSON types
  * Backend halts after 300 executed lines (in case of infinite loops/long traces)
  * Traces range from 10KB to 200KB (not bottlenecked)
  * Works in both python 2 and 3
* Frontend
  * Website, pythontutor.com
* Use cases available, three categories
  * Instructors using it as a classroom teaching aid
  * Digit textbooks with embedded python visualizations
  * Students using it while taking online CS courses, or for self-study
•Future work
* Run some formal studies with academic partners
  * Decide what new features to add from study results
    * Embedding question prompts, mini-quizzes, textual annotations, and discussion threads directly within visualization elements.
* Limitations
  * Steps through one line at a time and doesn’t show details of expression and subexpression evaluation (?)
  * Scalability (300 lines), not meant for debugging large systems
    * Look into cache and visually summarize large data structures to scale up
  * Works well for linked lists, but not more sophisticated data types
    * Add custom visualization for trees, graphs, numerical matrices, and other data structures
  * Add animations/smooth transitions between states
  * Currently (as of article being written) working to write backends for other languages (Ruby, JavaScript, Racket)
    * Parse trace to render audio for visually-impaired students




