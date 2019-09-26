Shallow Rendering - Shallow rendering (uses enzyme's render function) is helpful for writing unit tests for React. You can render a component one level deeper and verify what the render method returns without worrying about its child behavior components.

Static Rendering - Uses the enzyme's render function to render React components to static HTML.

Full Rendering - Full rendering mounts the components in the DOM, this helps to test the components that are wrapped in higher-order components.


