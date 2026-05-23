# Architecture Changes

## Component Responsibilities and Placements

I refactored the monolithic `DashboardPage.jsx` into a modular architecture to improve maintainability and reusability. The components are divided into two main categories: `shared` for generic, context-agnostic UI elements, and `dashboard` for components specific to the dashboard layout.

### `src/components/shared/`

These components are placed here because they are highly reusable across the entire application and have no knowledge of the dashboard's specific state or context.

1. **`StatCard.jsx`**
   - **Responsibility**: Renders a visually distinct card that displays a title, a large value, and an optional subtitle or child elements (like a progress bar).
   - **Props**:
     - `title` (string): The label for the statistic.
     - `value` (number | string): The primary value to display.
     - `subtitle` (string, optional): Additional context below the value.
     - `valueColor` (string, optional): Custom color for the main value (defaults to light gray).
     - `children` (ReactNode, optional): Used to inject custom content like the progress bar.
   - **Why these props**: Allows the component to be flexible enough to render various types of statistics without hardcoding specific styles or data logic.

2. **`TaskItem.jsx`**
   - **Responsibility**: Renders an individual task row with its title, tags, priority, completion toggle, and delete button.
   - **Props**:
     - `task` (object): The task data object containing id, title, completed status, priority, and tag.
     - `onToggle` (function): Callback when the completion checkbox is clicked.
     - `onDelete` (function): Callback when the delete button is clicked.
   - **Why these props**: By passing the task object and action callbacks, `TaskItem` remains purely presentational. It doesn't need to know how state updates happen.

### `src/components/dashboard/`

These components are placed here because they assemble the specific layout and interaction flow of the Dashboard page. They are tailored to the dashboard's needs.

1. **`DashboardHeader.jsx`**
   - **Responsibility**: Displays the application logo, branding, and a user greeting.
   - **Props**: None currently (as data is static), but in a real app, it would accept user profile data.
   - **Why these props**: Keeping it parameterless simplifies usage for static headers, isolating the header's layout code.

2. **`StatsRow.jsx`**
   - **Responsibility**: Composes the grid of `StatCard` components specific to the dashboard's top section.
   - **Props**:
     - `totalCount` (number): Total number of tasks.
     - `completedCount` (number): Number of completed tasks.
     - `progressPercent` (number): Calculated completion percentage.
   - **Why these props**: It acts as an intermediary, receiving the derived stats from the page level and passing them down to individual `StatCard` components.

3. **`AddTaskInput.jsx`**
   - **Responsibility**: Renders the input field and button for adding a new task.
   - **Props**:
     - `newTask` (string): The current value of the input field.
     - `setNewTask` (function): Updates the input field's state.
     - `addTask` (function): Triggers the addition of the new task to the list.
   - **Why these props**: It needs to read and update the controlled input state while delegating the actual "submit" action back to the parent.

4. **`TaskFilterBar.jsx`**
   - **Responsibility**: Renders the filter buttons (All, Active, Completed) and the search input field.
   - **Props**:
     - `filter` (string): The currently active filter.
     - `setFilter` (function): Updates the active filter state.
     - `searchQuery` (string): The current search text.
     - `setSearchQuery` (function): Updates the search text state.
   - **Why these props**: It directly controls the filtering parameters without needing to know how the actual filtering logic is implemented.

5. **`TaskList.jsx`**
   - **Responsibility**: Maps over the array of tasks and renders `TaskItem` components, or an empty state message if there are no tasks.
   - **Props**:
     - `tasks` (array): The filtered list of task objects to render.
     - `onToggle` (function): Passed down to `TaskItem`.
     - `onDelete` (function): Passed down to `TaskItem`.
   - **Why these props**: It needs the list of tasks to render and must pass the action callbacks down to the individual items.

## Scaling to 10x Larger

If the application were to scale to be 10x larger, I would implement the following architectural changes:

1. **Global State Management**: Instead of passing props down multiple levels (prop drilling), I would introduce Context API, Zustand, or Redux to manage global states like user sessions, theming, and perhaps the global task list if it needs to be accessed across multiple pages.
2. **CSS-in-JS or Utility Classes**: Inline styles become difficult to maintain and override at scale. I would migrate to CSS Modules, styled-components, or a utility-first framework like Tailwind CSS for better styling consistency and performance.
3. **Custom Hooks**: The state logic inside `DashboardPage.jsx` (adding, toggling, deleting, filtering) should be extracted into a custom hook (e.g., `useTasks`) to keep the component focused solely on composition.
4. **TypeScript**: Introducing static typing with TypeScript would be crucial to ensure data integrity, especially for the `task` objects and the various callback functions being passed as props.
5. **Component Library**: I would extract generic UI elements like Buttons, Inputs, and Badges into a foundational design system library (`src/components/ui/`) rather than hardcoding their styles repeatedly.
