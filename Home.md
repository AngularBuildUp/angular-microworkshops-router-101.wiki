## Use cases for this workshop
1. I want to be able to access my home page
2. I want to be able to access all related components in the application in the following routes
    1. Home page (contains all todos): `/todos`
    2. Child to home, contains all today's tasks: `/todos/today`
    3. Child page to home, contains all next 7 days tasks: `/todos/week`
    4. Child page to home, contains details about a specific todo: `/todos/:id`
    5. Child page to home, creates a new todo: `/todos/add`
3. I want to be able to redirect to `/todos` when navigating to root path `/`
4. I want to define child routes in route definitions. Root will be the `TodosComponent` and its children will be all other components in todos module.
5. I want to use the `RouterLink` directive to navigate to `/todos`, `/todos/today` and `/todos/week` from main menu links. This will be done in the menu HTML template.
6. I want to use imperative navigation on clicking any task, and navigate to details page.
7. I want to use a guard to control deactivation of the `TodoDetailsComponent` when user has unfinished changes.
8. I want to use a resolver when resolving data for `TodosListComponent`, `TodosTodayListComponent` and `TodosWeekListComponent`.