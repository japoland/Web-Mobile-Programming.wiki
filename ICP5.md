# Introduction
* ICP 5 covers REST APIs and Angular JS
 
# Objectives
* Build an application that allows the user to input a city and type of food and displays 5 search results using the Four Square API
* Build an application that allows the user to enter text and to choose a language and then displays the translation of the text to the chosen language using the Yandex Translate API

# Approaches/Methods
* We set up an account with Four Square to obtain the necessary client ID and client secret to send with the API request
* Then it was a matter of parsing the response values and pushing them to a the venueList array. 
"for(i = 0; i < 5; i++){
   $scope.venueList.push({name: data.response.venues[i].name, id: data.response.venues[i].id, location: 
   data.response.venues[i].location});
}"
* Later we used Angular JS to display the names of the restaurants and ng-click and ng-show to show\hide the address of the restaurant when the user clicks the restaurant name in the search results list.
"<li ng-repeat="venue in venueList" style="font-size: x-large; color: #5e5e5e; text-align: center; list-style: none">
   <a href="" ng-click="display=!display">{{venue.name}}</a>
   <p ng-show="display">Address: {{venue.location.address}}, {{venue.location.city}}, {{venue.location.state}} 
      {{venue.location.postalCode}}</p>
</li>"
* For the Yandex API we also created an account to obtain a client key
* We hard coded a few languages in a datalist field in the html file
# Workflow
* We divided the work between group members
* The code for the restaurant task was mostly completed prior to class with the exception of the ng-click and ng-show functionality
* The code for the translation task was mostly completed during class with a few changes completed after class
# Datasets
* Code provided by instructor was used as a starting point
# Parameters
* Parameters were provided by instructor
# Evaluation & Discussion
* Parsing the API response was tricky at times
# Conclusion
* We divided up the tasks between team members and completed the ICP