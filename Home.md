## Use cases for this workshop
1. I want to be able to access my home page when navigating in '/'
2. I want to be able to access all related components in the application in the following routes
    1. Home page (contains all todos): `/todos`
    2. Child to home, contains all today's tasks: `/todos/today`
    3. Child page to home, contains all next 7 days tasks: `/todos/week`
    4. Child page to home, contains details about a specific todo: `/todos/:id`
    5. Child page to home, creates a new todo: `/todos/add`
3. I want to be able to redirect to `/todos` when navigating to root path `/`
4. I want to define child routes in route definitions. Root will be the `TodosComponent` and its children will be all other components in todos module.
5. I want to use the `RouterLink` directive to navigate to `/todos`, `/todos/today`, `/todos/week`, `/todos/add` and `/todos/:id` from templates. Templates to work with:
    1. `header-nav.component.html`
    2. `sidebar-nav.component.html`
    3. `not-found.component.html`
    4. `todos-list.component.html`
    5. `todos-today-list.component.html`
    6. `todos-week-list.component.html`
6. I want to use imperative navigation on components `todo-add.component.ts` and `todo-detail.component.ts` in their respective `submit` and `cancel` methods, navigating to either the return URL that comes in the query string or the home page if absent. I also want to navigate to `not-found.component` route if the todo is not found when activating the `/todos/:id` related route.
7. I want to use a guard to control deactivation of the `/todos/:id` and `/todos/add` routes when user has unfinished changes, implementing component agnostic validation.
8. I want to use a resolver when resolving data for `todos-list.component.ts`, `todos-today-list.component.ts` and `todos-week-list.component.ts`.