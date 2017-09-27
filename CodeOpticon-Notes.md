_Link to complete [CodeOpticon Paper][Paper]_

### Summary  
Codeopticon was created to help experts tutor and teach multiple students, who are novices to programming, at one time. The program contains a dashboard of student environments that are placed in a grid system. This tile system is dynamically updated depending on the student's responsiveness. The students are equipped with a text editor, visual debugger (that runs on PythonTutor) and a chat that can privately directly message the instructor.

### Notes  
_**Abstract**_
* One-on-one tutoring from human expert is great to overcome learning barriers
* Way more learners than experts
* Codeopticon enables one expert to tutor, monitor, and chat with dozens of learners at one time.
* Learner workspace: Editor, Compiler, Visual Debugger
* Expert workspace: Real-time view of each learner’s workspace in tile form, embedded chat window

_**Introduction**_
* Learning a programming language is difficult, even more so when alone
* One-on-one tutoring from a human expert is one of the most effective ways for novices to overcome the challenge of learning a language
* One-on-one tutoring does not scale, for example, intro comp sci courses can enroll hundreds of students to one lecturer.
* One solution is **asynchronous interfaces** (forums, mailing lists, Q&A sites)
  * Problem with this is that some learners may not even know what to ask, or phrase their question incorrectly.
* Codeopticon is a real-time, one-to-many tutoring interface that embodies a novel synchronous approach for helping multiple learners at one time
* Three main features:
  1. Learner’s online workspace: Editor, Compiler, and Visual Debugger
  2. Tutor’s dashboard: View of all learner’s workspaces in a grid system, most active participants are actively shuffled to the tutor’s main field of view
  3. Tutor can start a one-on-one chat with any learner
* Design inspired by both observing tutors working in computer labs and by the analysis of log data from over 65,000 learners.
* Central challenge was to create an interface that enables a single tutor to effectively monitor and help as many learners as possible in real time.

_**Related Work**_
* Codeopticon focuses on situational awareness tools to provide the tutor with the best data in their main field of view
* Dashboard was created to auto update and move the most active learners to the tutor’s main field of view to minimize cognitive load
* Borrowing from CrowdScape, Codeopticon was designed to provide a tutor an easy window into a learners workspace so that the tutor can recognize when to intervene
* OverCode aggregates thousands of student responses into a single programming assignment, Codeopticon borrows from this loosely by aggregating multiple workspaces into a tutor’s dashboard.
* RIMES allows an instructor to embed interactive assignments within lecture videos, Codeopticon borrows from this loosely by seeing embedded real-time updates of a student’s workspace
* Chat rooms (such as Google Hangouts) influenced the design of a one-on-one private chat between tutor and learner
* GoogleDocs and Cloud9 influenced the real-time portion of Codeopticon

_**Formative Observations and Design Goals**_
* TA’s helping students in introductory courses were observed to help formulate the design goals for Codeopticon
  * Many TA’s wished that they could help more students without having to walk back and forth in a computer lab
  * Many TA’s were unsure about what to do when the lab is silent and many students are working on different portions of code
* Codeopticon’s primary use case is in large-scale online education settings such as MOOCs, which contain a much larger and more heterogeneous learner population.
* Three Design Goals:
  * Scale – Tutor should be able to remotely monitor up to several dozen learners at once. Interface should enable the tutor to quickly recognize when a particular learner is stuck so that the tutor can step in to offer proactive help via chat.
  * Mutliplexing – A tutor should be able to help multiple learners at once without losing context.
  * Heterogeneity – Learners arrive and leave at unpredictable times, each work on their own independent pieces of code at their own pace, and have varying levels of expertise.

_**Codeopticon Design and Implementation**_
* Deployed as a standard Web app.

_**Augmenting an Online Coding Workspace**_
* Used and recorded data from Python Tutor
* Current prototype does not allow for a learner to summon a tutor (future goal)

_**Codeopticon Tutor Interface**_
* Tutor monitoring and chat system implemented in HTML5, real-time status updates and chat powered by WebSockets with socket.io

_**Real-time Text Diff Visualization**_
* As learner is typing and editing their code, the tutor can see additions in green and deletions in red
* This is similar to GitHub, except each learner has their own comparison
* Dynamic approach to visualizing text diffs within each tile
  * **Debouncing Diffs** – Used Google’s diff-match-patch library; debouncing is applied by computing a diff only after the learner stops typing for at least 1 second.
  * **Visualizing Insertions and Deletions** – After debouncing, every diff will show up in real time within its tile, with insertions in green and deletions in red.
  * **Gutter Highlights** – Depending on insertion or deletion, the gutter (where the numbers for each line are) will be colored the same as well.
  * **Auto-scrolling** – Each tile can only show ~20 lines of code, tile automatically scrolls vertically to center around a changed line when an edit occurs
  * **History Slider** – Tutor can see all past activity for a learner by dragging the slider at the bottom of their tile and the display will update to show past states.

_**Dynamic Tile Reshuffling**_
* Codeopticon fits 10 tiles on a laptop, around 15 on a 30-inch monitor.
  * **NOTE**: Default setup works well as long as there are <= 15 learners
* Adding more rows would only add to the confusion as scrolling would be introduced
* Fragmentation would occur due to learners arriving and leaving at unpredictable times. Some tiles would be super busy, others would be inactive and / or empty
* To minimize scrolling and fragmentation, dynamic reshuffling was introduced.

[Paper]: http://pgbovine.net/publications/Codeopticon-one-to-many-tutoring-interface_UIST-2015.pdf