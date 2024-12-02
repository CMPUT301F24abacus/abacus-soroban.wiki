# What we did to address feedback from Nic (for November 8th)

[TA Feedback.pdf](https://github.com/user-attachments/files/17684856/TA.Feedback.pdf)

In response to our submission for project part 2 submission, Nic (our TA) primarily focused on the design of our UI. Among many other things, during the development of Soroban leading up to the submission on Nov. 8th, there has been an iterative focus on redesigning the UI.

First, “skeleton” classes were made to ensure all the components needed for functionality were present. 

Next, a design of a theme was implemented to ensure consistency across the UI screens. This is reflected in both the UI storyboards and the design of the app as submitted on Nov. 8th.

We plan to continue working on the UI as the project progresses and as more feedback is given.



# What we did to address feedback (for December 2nd)

[Addressing TA Feedback.pdf](https://github.com/user-attachments/files/17972623/Addressing.TA.Feedback.pdf)

Test Cases
Unit tests have not changed as model and controller classes have not been modified in such a way that would require new tests that would not be redundant and/or trivial.

Regarding UI tests, much work was done to improve them. Solutions were found to allow tests to be run on activities that require Firebase, and thus most intent tests were able to pass. This being said, certain test cases that relied entirely on Firebase data retrieval (like admin recycler view testing) were determined to be too complicated and elaborate for UI testing.

Similarly, certain cases like Image & QR retrieval/display were also deemed to be impractical to test, as they would require test data to exist on Firebase, something that would render these tests incomplete should said Firebase test data be removed, moved, etc.

When all’s said and done, we had continued to place great effort into creating and fixing our UI tests to a sufficient degree.

UML Diagram
Efforts were made to make UML more clear.
We split them up into several UML diagrams to reduce clutter.

UI Mockups, Storyboard Sequences
In our part 3 submission, only the Storyboard Sequences had been updated to reflect the current state of the app.
For our part 4 submission, we ensured that both UI Mockups and Storyboard Sequences were properly updated.

Tool Use
Greater efforts were made to delete stale branches.

Documentation
Java Doc comments have been added to most if not all classes and public methods.
Java Doc .html file have also been generated.

Relative Quality
Great work was put into improving the style and flow of the app, with especially greater emphasis placed upon app navigability.
Additionally, stress testing was conducted to reduce the number of bugs present in the app.

Miscellaneous Feedback
A suggestion to implement “names” into searching for Profile Browsing was made and done.




