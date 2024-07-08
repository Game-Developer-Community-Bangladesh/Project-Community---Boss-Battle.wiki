# Common Coding Standards for Unity

To maintain consistency and quality in our Unity project, please adhere to the following coding standards:

## General Guidelines

1. **Readability:**
   - Write clean, readable, and maintainable code.
   - Use meaningful and descriptive names for variables, methods, and classes.

2. **Documentation:**
   - Comment your code where necessary.
   - Use XML documentation for public methods and classes.

3. **Consistent Formatting:**
   - Use consistent indentation (4 spaces per indent level).
   - Follow the project's existing code style for braces, spacing, and line breaks.

## Naming Conventions

1. **Classes and Methods:**
   - Use PascalCase for class and method names.
   - Example: `PlayerController`, `CalculateScore`

2. **Variables and Fields:**
   - Use camelCase for variables and fields.
   - Prefix private fields with an underscore.
   - Example: `int playerScore;`, `private int _currentHealth;`

3. **Constants:**
   - Use ALL_CAPS with underscores for constants.
   - Example: `const int MAX_LIVES = 3;`

## Unity Specific Guidelines

1. **GameObject and Component Access:**
   - Use `GetComponent<>()` sparingly and cache references where possible.
   - Example:
     ```csharp
     private Rigidbody _rigidbody;
     
     void Start() {
         _rigidbody = GetComponent<Rigidbody>();
     }
     ```

2. **Public Fields:**
   - Avoid using public fields for configuration. Use `[SerializeField]` for private fields instead.
   - Example:
     ```csharp
     [SerializeField] private float _speed;
     ```

3. **MonoBehaviour Methods:**
   - Use Unity's event functions (e.g., `Start()`, `Update()`) appropriately.
   - Keep `Update()` methods efficient to avoid performance issues.

## Code Structure

1. **Organize by Feature:**
   - Group related classes and assets into folders by feature or functionality.
   - Example: `Player`, `Enemy`, `UI`

2. **Single Responsibility Principle:**
   - Ensure each class has a single responsibility.
   - Split complex classes into smaller, more manageable ones.

## Best Practices

1. **Error Handling:**
   - Handle exceptions gracefully and log errors appropriately.
   - Avoid using empty catch blocks.

2. **Optimization:**
   - Profile and optimize code to ensure good performance.
   - Avoid unnecessary calculations in `Update()` methods.

3. **Version Control:**
   - Commit small, logical changes with clear commit messages.
   - Regularly pull changes from the main branch to avoid conflicts.

4. **Prefab Usage:**
   - Use prefabs for reusable GameObjects.
   - Apply changes to prefabs rather than individual instances.

## Example Code

Here's an example of well-structured Unity C# code:

```csharp
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    [SerializeField] private float _speed = 5f;
    private Rigidbody _rigidbody;

    void Start()
    {
        _rigidbody = GetComponent<Rigidbody>();
    }

    void Update()
    {
        Move();
    }

    private void Move()
    {
        float moveHorizontal = Input.GetAxis("Horizontal");
        float moveVertical = Input.GetAxis("Vertical");

        Vector3 movement = new Vector3(moveHorizontal, 0.0f, moveVertical);
        _rigidbody.AddForce(movement * _speed);
    }
}
```

By following these coding standards, we can ensure a high-quality and maintainable codebase for our Unity project. Thank you for your cooperation and contributions!