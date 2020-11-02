# Introduction
To-do-app is an application which helps to manage tasks. The user can add new task to to-do list, update and easy delete it, separately or whole list when the tasks are completed. The app has minimalistic design and simply functionality. The application has been created by using Model-View-Controller (MVC): an architectural design pattern that separates three main functionalities: Model–View–Controller.

# The Model Layer
The model layer is responsible for handling data. This includes representing data within the app, persisting data across different kinds of storage, and translating data across models.
# The View Layer
The view layer is responsible for displaying the user interface.
# The Controller Layer
 The controller layer is responsible for handling user input and interactions.

***

# Project Structure
The Model Layer
Store.js and model.js files contain the model layer. It creates new model instance and connects it with the storage.
Model.js file - 
create - It creates a new todo model and saves it in the storage.
read - It finds and returns a model in storage, if the query isn’t given, returns everything.
update - It updates a model, every action based on unique ID.
remove - It removes a model from storage.
removeAll - It removes all data from storage.
getCount - It counts active, completed and total tasks by finding them in the storage.
Store.js - 
It manages data storage by using the local session storage.
save - It saves new todo in  storage with new Id.
remove - It removes todos from the storage.

The View Layer
View.js and Template.js files contain the view layer. The template file contains html string templates for different ui elements that have placeholders for data. They take in data from the model layer, replace the placeholder with them and return the ui html. 
View.js file-
bind - It takes a todo application event and registers the handler.
render - It renders the given command with the options.
Template.js file-
It delivers template function to display list items, change button states, escape characters.

The Controller Layer
The controller.js file contains the controller layer. It is responsible for handling user interaction. It queries and updates the models and trigger view renders in response to user actions.
setView - It loads and initialize the view.
showAll - It displays all items in the todo-list.
showActive - It renders uncompleted tasks.
showCompleted - It renders completed tasks.
addItem - It creates new todo task, saving it in the local storage by adding ID.
editItem - It starts editing mode of todo task by matching with the correct ID.
editItemSave - It successfully edits item and save the changing by using matched ID.
editItemCancel - It cancels the item editing mode.
removeItem - It removes item from to-do-list and storage by using its ID as a parameter.
removeCompletedItems -  It removes all completed tasks.
toggleComplete - It gives ID and updates the state of completeness of task in the storage.
toggleAll -  It changes the state of completeness of the tasks: on/off.

Helpers.js
It contains a bunch of helper methods for querying the selectors and encapsulating the DOM.
