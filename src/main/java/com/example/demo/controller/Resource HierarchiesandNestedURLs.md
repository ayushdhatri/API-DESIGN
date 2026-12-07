Resource hierarchies help express relationships between resources in a REST API.

Nested URLs work particularly well for accessing collections within a parent, creating related resources, and identifying children whose identities depend on their parents.

Flat URLs are often better for resources with globally unique identifiers that clients need to access independently.

Avoid excessive nesting, use query parameters when filtering a broader collection is more natural, and don't assume database relationships must map directly to URLs.

The goal isn't to build the deepest or most detailed hierarchy. It's to design a clear, consistent resource structure that matches how clients actually use the system.

A good resource hierarchy makes relationships easy to understand without making resources unnecessarily difficult to access.

api && api && api && api && api && api