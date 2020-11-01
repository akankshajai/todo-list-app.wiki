# Testing Results
1. Typo mistake:

js/controller.js (line 95)
Controller.prototype.adddItem
Fixed:
Controller.prototype.addItem

2. Associated label to the input with a class

<input class="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>
Fixed:
<input class="toggle-all" id=” toggle-all” type="checkbox"> 

3. To check there will be no duplicate ids in storage object while saving todo in the database.

# Automatic Jasmine Testing

'should show entries on start-up' -> the ‘todo’ array should be empty, when the application starts
'should show all entries without "all" route' => It shows total count of the tasks, array can be empty or filled it with the tasks
'should show active entries' => the completed tasks which are set to false (completed = false)
'should show completed entries' => the completed tasks which are set to true (completed = true)
'should show the content block when todos exists' => create a list of the tasks, when they exist
'should highlight "All" filter by default' => sets 'all' as default, takes total count, even if it's empty
'should toggle all todos to completed' => updates all tasks as completed (model component)
'should update the view'=> updates the status as completed (view component)
'should add a new todo to the model' => adds new task to the list
'should remove an entry from the model' => removes todo task (model component), empty array
