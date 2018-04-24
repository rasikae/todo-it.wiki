Welcome to the todo-it wiki!

In its current state, Todo-It is a functional task management web application that uses Python and Django for the backend and database.

Users are to navigate to (localhost)/task where they are prompted to register or log in, following which they are redirected to (localhost)/home, the Todo-It homepage. The user can select the profile icon and log out to return to this page.

For the home page, the user can click the Todo-It logo in the top left corner to return here at any time.

Tasks are created by selecting the "+" in the top right corner of the main window. Date fields must be input as xx/xx/xx or xx/xx/xxxx. A Parent project can be selected for any task. Subtasks are created by selecting ">" from the bottom of the new task form. Here you can choose the task it belongs to.

Tasks are displayed in the main window with their data shown. Subtasks are listed within their parent task.

Projects are displayed in the sidebar, and are created by selecting the "+" in the bottom left corner. Clicking a project will cause the main window to display only tasks associated with that project.

There are multiple sorting options available at the top of the main window, which change the display order of the tasks below. There are also options for Day and Week views which only display tasks due for the current day or week.

Next to the sort options is the edit Add Collaborator button, which requests a username. This user will then be able to view all of your tasks in addition to their own at the bottom of the screen in an area labelled "Shared with You".

Users can elect Edit Task at the top of the main window in order to modify different fields. Currently, all data must be reentered regardless of whether it is changed or not.

If a user is signed in to google calendar, then the Export to Google Calendar button on the top of the main window will request a task name. This task will then be exported as an all day event to the user's Google Calendar. 
