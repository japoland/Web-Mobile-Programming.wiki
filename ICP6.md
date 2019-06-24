# Introduction
* ICP 6 covers MongoDB
 
# Objectives
* Modify a MongoDB tree so that you can drag and drop the image as well as zoom and pan with auto-sizing. The tree should also be collapsible.

# Approaches/Methods
* We used d3.behavior.zoom to zoom\pan

.call(d3.behavior.zoom().on("zoom", function () {
        svg.attr("transform", "translate(" + d3.event.translate + ")" + " scale(" + d3.event.scale + ")")
    }))

# Datasets
* Code provided by instructor was used as a starting point
# Parameters
* Parameters were provided by instructor
# Evaluation & Discussion
* The collapsible tree was confusing. The resources provided in class did not provide enough information to complete the task. Smaller tasks that build on each other would have helped to better learn the material.
# Conclusion
* We divided up the tasks between team members and completed the ICP