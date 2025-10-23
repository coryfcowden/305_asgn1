1. GUI to Build

Create a window titled “Assignment 01” with a menu bar containing File, Action, and Help.

Under File, implement the option Open.

On the left side, add a scrollable list or text area to display the file names from a selected folder.

In the center, add three sections: Complexity, Size, and Overall.

• Complexity: display a rectangle sized by the number of control statements.

• Size: display a rectangle sized by the number of lines.

• Overall: display a face (happy or sad) depending on file annotations.

Add a status bar at the bottom to show short messages.

 

2. Behavior

When the user selects File → Open, show a JFileChooser to select a folder.

Read all file names in the folder and display them in the list or text area.

Always use the first file in the list for analysis:

• Count lines → use this for the Size rectangle.

• Count keywords if, switch, for, while → use this for the Complexity rectangle.

• Compare the two rectangles visually: for example, 100 lines and 100 control statements should produce same-sized boxes.

• If the file contains both @author and @version → happy face.

• If the file contains exactly one of them → neutral face.

• If the file contains none → sad face.

Update the status bar with progress and messages.

 

3. Collaboration Guidelines

You may work individually or in a team of two.

Only one team member submits.

You will receive a grade only if your name is listed as an @author in the source code.

 

4. Coding and Development Standards

Follow Clean Coding principles reviewed in class.

Use Maven for project management.

Implement logging with the Logger library used in this course.

Keep parsing/metrics logic separate from drawing code.

 

5. Submission Requirements

Submit the full source code

Submit a class diagram that shows your design.
