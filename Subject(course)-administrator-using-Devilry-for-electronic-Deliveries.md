## Choose the administrator interface
As a course administrator, you can administer the assignments on a period (semester) and the examiners/correctors. To enter the _administrator_ interface, select the _administrator_ tab once you are logged in.

![How to choose the administrator interface](images/administrator-interface-highlight-tab.png)

## The dashboard
In the _administrator_ tab, you can search for anything related to the subjects/periods (semesters) where you are registered as administrator.

## Create an assignment

![Screenshot](images/administrator-select-create-assignment.png)

To create an assignment, click the button named _Assignment_. Here you need to enter the name of the assignment and the period (semester) where this assignment belongs. The publishing time is when the students will be able to see the assignment.

If you only use Devilry to give feedback, but students deliver through an alternative channel, remember to select _non-electronic_ in the field labled _how students add deliveries_. This can also be used if the students deliver through an alternative electronic system such as email.

## Add students
_Only_ students added to an [[AssignmentGroup]] on an assignment can add deliveries to the assignment. Other student do not even see the assignment.

![Screenshot](images/administrator-create-groups.png)

Add students by clicking the _Students_-button at the left on the toolbar. Click the _Create groups_-button and choose either _manually_ or an automated import made for your local institution if that is available. The next step is to create a deadline for the assignment and then you're done.

### Groups / student teamwork
If students can or must work in groups you can create [[AssignmentGroup]]s containing multiple students. All the students on the [[AssignmentGroup]] will have permission to make deliveries and view the grade given by the examiner(s).


## Choose a grade Editor
The _grade editor_ defines how examiners give feedback to students on the assignment. To choose a _grade editor_, press the button "Grade Editor" in the toolbar, and from the drop down, press _Change grade editor_.

![Screenshot](images/administrator-grade-editor-menu-and-selection.png)

- For assignments graded approved/not approved, you should choose the **Approved** editor.
- **Simple schema/form** is good for assignments where multiple parts should be evaluated individually. For example: assignments with multiple subsections, or assignments where students should deliver multiple files, and each file is evaluated individually.
- With the **Automatic grading**-editor, you can map a range of points to a text. For example: _E_ requires 20 points, _D_ requires 40 points, ..., _A_ requires 90 points. Examiners provides the number of points, and Devilry automatically sets the grade as you have specified.

Some of the grade editors require configuration. If this is the case, you get a clear warning message after you have saved your choice of grade editor. Follow the instructions in the warning message to configure the grade editor.

### Important notice about grade editors
You can change and re-configure the grade editor at any time. However changes to the grade editor does not affect feedbacks that have already been given. Therefore, it is rarely a good idea to change the grade editor once the examiners have started their work.


## Manage examiners
The examiners who will correct the deliveries made by students must be given access to the assignments. More correctly, they must be added as examiners on the [[AssignmentGroup]]s that they should correct/give feedback to.

![Screenshot](images/administrator-select-set-examiners.png)

Do this by marking all the students (groups) that should be given an examiner and press the "Advanced" button and choose "Change examiners". You have a few choices:

* _Replace:_ Replace the current examiner(s) with the new examiners you choose.
* _Add:_ Add new examiners to the selected students in addition to the current examiners already registered.
* _Random distribute:_ Randomly distribute examiners of your choosing on the selected students.
* _Clear:_ Remove the examiners from the selected students.
* _Match tagged examiners to equally tagged groups_: Typically used to set examiners as they are registered in another system that is synced with Devilry. For Norwegian universities, students and examiners are typically tagged with their classes/groups from _Felles Studentsystem_. If your System-administrator has tagged examiners and [[AssignmentGroup]]s (you see the tags of groups in parenthesis when you import groups), this option sets equally tagged examiners to these groups.


## Who qualifies for final exams?

At the end of the period(semester) you will probably want to take a look at the guide to [[Register the students that qualify for final exams]]
