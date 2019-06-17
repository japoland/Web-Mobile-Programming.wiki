# Introduction
* ICP 3 covers jQuery and AJAX
 
# Objectives
* Build an app that allows the user to type in a color and click "Add to Favorites". The color will be displayed on the right side of the screen. If the user hovers or clicks on a color in the favorites display, it should display the color and rgb information on the left side of the screen.
* Create an app to retrieve details of a GitHub user (name, ID, profile picture, etc). 
* Add drop down list functionality to a to do list. One option should be "pending". Another option should be "done" and the list item should be crossed out when this option is selected. Another option should be "delete" and the item should be deleted when this option is selected.
* Add a text or picture hint to the Hangman applications

# Approaches/Methods
* Used $each to append the initial values of the colors array to #colors
* Use the following code for event handler to add a new color to the favorites after clicking the "Add to Favorites" 
  button: Add $('#add-to-favorite').on('click', function(){addBox(color); var removed = colors.pop(); $('#color').val('');     
  $('#color').focus();
* Use the following code for event handler to display color and rgb information when clicked (similar to code for event 
  handler for hover) $('#colors div').on('click', function(){let color = $(this).css('backgroundColor'); 
  setPreviewColor(color);
* GitHub: create instance, prepend data to #profile, append data to .avatar, and append data to .information
* To do list: add <select> and <option> values when running "Add to List" function and add onchange so that when the 
  option is changed the code updates appropriately
# Workflow
* One of the projects was primarily completed before class, one was completed in class and the other two were completed after class
* Each group member contributed to the code
# Datasets
* Code provided by instructor was used as a starting point
# Parameters
* Parameters were provided by instructor
# Evaluation & Discussion
* We struggled the most with the pick my favorite color task and the event handlers for the hover\click of the favorite colors specifically. It took us a while to determine we needed to submit the css('backgroundColor) information in order for it to work correctly.

$('#colors div').hover(function(){
        setPreviewColor($(this).css('backgroundColor'));
    });

    $('#colors div').on('click', function(){
        let color = $(this).css('backgroundColor');
        setPreviewColor(color);
# Conclusion
* Our group worked really well on dividing up these tasks and completing the ICP as a team.