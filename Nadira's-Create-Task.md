## Description: Rgb with grayscale feature (Katie made) that dynamically changes RGB values. In the process of making pinkscale feature.

Overview of the CB "Create Performance Task"
Final program code (created independently or collaboratively)
A video that displays the running of your program and demonstrates functionality you developed (created independently)
Written responses to all the prompts in the performance task (created independently)
Scoring guidelines and instructions for submitting your dry run performance task are the same as those on the AP Computer Science Principles Exam page on AP Central. The differences: document code, answers, and place Video link on Wiki/Jekyll Page; incorporate code into your PBL project.
Final Program Code Requirements:

Instructions for input from one of the following:
the user (including user actions that trigger events)
Example: in rgb.html (button that toggles grayscale and regular image by user input)
img class="img-responsive py-3" id=img{{loop.index}} alt="" width="256" height="Auto" src="{{image.base64}}">
                            <p hidden id="img_orig{{loop.index}}">{{image.base64}}</p>
                            <button onclick="toggle()">Grayscale!</button>
var imageType = 2;
        function toggle() {
            if (imageType == 2) {
                $('#colorscale').hide()
                $('#grayscale').show()
                imageType = 1; <!-- allows for toggling back and forth -->
            } else {
                $('#grayscale').hide()
                $('#colorscale').show()
                imageType = 2; <!-- allows for toggling back and forth -->
            }
        }

Use of at least one list (or other collection type) to represent a collection of data that is stored and used to manage program complexity and help fulfill the program’s purpose
Example: in image.py
def image_data(path=Path("static/rgb/"), img_list=None):  # info: path of static images is defaulted
    if img_list is None:  # info: color_dict is defined with defaults and these are the images showing up
        img_list = [
            {'source': "Ceramics 2", 'label': "Katie Hickman", 'file': "katiergbbb.jpeg"},
        ]

At least one procedure that contributes to the program’s intended purpose, where you have defined:
the procedure’s name
the return type (if necessary)
one or more parameters
Example:

An algorithm that includes sequencing, selection, and iteration that is in the body of the selected procedure
Example:

Calls to your student-developed procedure
Example:

Instructions for output (tactile, audible, visual, or textual) based on input and program functionality
Example: