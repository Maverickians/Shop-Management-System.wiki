# Report on Mockito

## Introduction
Mockito is a widely-used mocking framework for Java applications that simplifies unit testing by allowing developers to create and configure mock objects. These mocks simulate the behavior of real objects, enabling isolated testing of components without relying on their actual implementations. Mockito is particularly useful in scenarios where dependencies are complex, slow, or impractical to use during testing.

## Features
- **Easy Mock Creation**: Provides a simple API to create mock objects using the `mock()` method.
- **Stubbing Methods**: Allows developers to define how mock objects should behave when specific methods are called using the `when(...).thenReturn(...)` syntax.
- **Verification of Interactions**: Enables verification of method calls on mock objects, ensuring that the expected interactions occurred during the test.
- **Argument Matchers**: Offers flexible matchers to validate method calls, making it easier to work with complex parameters.
- **Integration with Testing Frameworks**: Seamlessly integrates with popular testing frameworks like JUnit and TestNG.

## Benefits
- **Isolation of Components**: By mocking dependencies, developers can test components in isolation, leading to more focused and reliable tests.
- **Enhanced Test Coverage**: Mockito allows for testing various scenarios and edge cases without needing actual implementations.
- **Improved Code Quality**: Encourages the development of modular code, as developers are required to think about the interfaces and interactions between components.
- **Faster Tests**: Since mock objects do not rely on actual implementations, tests can run faster, improving overall development efficiency.

## Defects
- **Over-Mocking**: Developers may fall into the trap of over-mocking, which can lead to tests that are too rigid or not reflective of real-world scenarios.
- **Complexity in Setup**: For highly intricate scenarios, the setup of mocks can become complex and hard to maintain.
- **Lack of Realism**: Tests that rely too heavily on mocks may miss integration issues that could arise when real objects are used.

## Example with Code
Here’s a basic example demonstrating the usage of Mockito in a unit test:

### Code Example
```java
import static org.mockito.Mockito.*;
import org.junit.jupiter.api.Test;

class User {
    private String name;

    public User(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}

interface UserRepository {
    User findUserById(int id);
}

class UserService {
    private UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User getUserById(int id) {
        return userRepository.findUserById(id);
    }
}

public class UserServiceTest {
    @Test
    public void testGetUserById() {
        UserRepository mockRepository = mock(UserRepository.class);
        UserService userService = new UserService(mockRepository);

        when(mockRepository.findUserById(1)).thenReturn(new User("John Doe"));

        User user = userService.getUserById(1);

        verify(mockRepository).findUserById(1);
        assertEquals("John Doe", user.getName());
    }
}

---


 [Know About Mockito](https://github.com/Maverickians/Shop-Management-System/blob/main/Docs/Know_About_Mockito.pdf)