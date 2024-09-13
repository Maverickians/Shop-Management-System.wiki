# Coding Standard

## Naming Convention:
### Explanation why chosen:

- **Classes**: Use PascalCase (capitalize the first letter of each word). Example: MainActivity, UserProfile.
- **Methods**: Use camelCase (capitalize the first letter of each word except the first one). Example: getUserData(), loadSettings().
- **Variable**: Use meaningful names in camelCase. Example: userName, orderId.
- **Constant**: Use UPPER_CASE with underscores separating words. Example: MAX_USERS, DEFAULT_TIMEOUT.

---

## Layout:
### Indentation and Spacing:
- Use 4 spaces per indentation level (avoid tabs).
- Add one blank line between method declarations for readability.
- Keep line length to a maximum of 80–100 characters for readability.

### Braces:
- Place the opening brace on the same line as the declaration (K&R style).
- Always use braces for `if`, `else`, `for`, `while`, and `do` statements, even if the block is a single line.

#### Example click here.

---

## Comment:
- **Single-line comments**: Use `//` for single-line comments to explain code logic.
- **Block comments**: Use `/* */` for longer descriptions.
- **JavaDoc comments**: Use `/** */` to document classes, methods, and functions.

#### Example click here.

---

## Member Order:
#### Link of why this order:
1. Constants
2. Static Fields
3. Instance Variables
4. Constructors
5. Static Methods
6. Public Methods
7. Protected Methods
8. Private Methods
9. Getters and Setters
10. Inner Classes/Interfaces

---

## Explanation:

### Member Order:
- Constants are values that never change and apply to the whole class. Placing them at the top ensures they are easily accessible and noticeable.
- Static fields belong to the class rather than an instance, so keeping them near the top makes it clear which members apply across all instances.
- Fields represent the state of an instance of the class. Listing them before methods makes it easy to understand the structure and attributes of a class. Group them by visibility (i.e., private, protected, and public) with private fields coming first to emphasize encapsulation.
- Constructors initialize the object, so it’s logical to place them after fields to show how an object is constructed from the fields defined above.
- Static methods operate on static fields or do not require an instance of the class. Keeping them after constructors helps differentiate between class-level and instance-level functionality.
- Public methods define how other classes can interact with this class, so placing them next clarifies the class's external behavior. Public methods should be listed before private methods as they form the external API of the class.
- Protected methods may be overridden by subclasses, and listing them after public methods makes it clear which methods are intended to be used and possibly modified by child classes.
- Private methods are internal to the class and should be placed after public methods since they are only used by the class itself. Keeping them at the bottom keeps the focus on the public-facing API and functionality first.
- Some teams prefer placing getters and setters near the end or just after fields. Getters and setters are often simple methods that don’t require much cognitive load, so their position is flexible.
- Nested classes or interfaces are placed at the end to avoid distraction from the primary functionality of the class. They're usually specialized and used within the class itself.

---

## Naming Conventions:

PascalCase and camelCase offer clear visual cues that help developers quickly identify what a name represents. PascalCase is used for classes to distinguish them as a type or object, while camelCase is used for methods and variables to show they perform an action or hold a value.

These conventions have been chosen because they break up names into readable words without needing extra symbols like underscores.

The official Java style guide and most major frameworks (like Android) endorse PascalCase for classes and camelCase for methods/variables. Sticking to these conventions helps your code integrate smoothly with libraries, APIs, and other developers’ projects.



## Example for Layout (Braces):

```text
public void doSomething() {
    if (condition) {
        // Do something
    } else {
        // Do something else
    }
}  




##(Comments):




/**
 * Retrieves user data based on the user ID.
 *
 * @param userId The ID of the user.
 * @return User data as a String.
 */
public String getUserData(int userId) {
    // Logic to retrieve data
}   

## [PDF document is here](https://github.com/Maverickians/Shop-Management-System/blob/main/Docs/Coding%20Standard%20(main).pdf)






