# Routing and Task Filtering

The application uses Vue Router to filter tasks.

Routes:

/all → Displays all tasks
/completed → Displays completed tasks
/pending → Displays pending tasks

Filtering Logic:

Routes dynamically determine which tasks to display based on completion status.

This approach keeps the UI clean and leverages router-based navigation instead of manual filtering buttons.
