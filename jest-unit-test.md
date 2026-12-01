# Knowledge related to Jest unit tests

### jest.requireActual('react') vs jest.requireMock('react')
- jest.requireMock: Gets the mocked version of a module
- jest.requireActual: Gets the real implementation of a module, bypassing Jest mocks. Useful when mocking a lightweight react element.

### clearAllMocks vs resetAllMocks
- clearAllMocks: Clears mock call history but keeps mock implementations
```
const mockFn = jest.fn().mockReturnValue('hello');
		mockFn();
		expect(mockFn).toHaveBeenCalledTimes(1);
		jest.clearAllMocks();
		expect(mockFn).toHaveBeenCalledTimes(0);
		expect(mockFn()).toBe('hello'); // Implementation 유지
```
- resetAllMocks: Clears mock call history and resets mock implementations
```
const mockFn = jest.fn().mockReturnValue('hello');
		mockFn();
		expect(mockFn).toHaveBeenCalledTimes(1);
		jest.resetAllMocks();
		expect(mockFn).toHaveBeenCalledTimes(0);
		expect(mockFn()).toBe(undefined); // Implementation 초기화
```

### ; in front of mockReturnValue()
- ;(hooks.useApplicationData as jest.Mock).mockReturnValue()
;(hooks.useUser as jest.Mock).mockReturnValue()
A reason that you put ; is to prevent Javascript’s automatic semicolon insertion from treating the next line’s ( as a continuation of the previous line.)

### mockImplementation()
Allows you to provide a custom function implementation.
```
- const mockFn = jest.fn();
	mockFn.mockImplementation((a, b) => a + b);
	expect(mockFn(1, 2)).toBe(3);
```
When the return value depends on function arguments
When you need custom logic
When you need more control over the mock's behavior

### @testing-library/react: getByRole vs queryByRole
getByRole is for elements you expect to exist. queryByRole is for checking whether an element is absent.

### As jest.Mock vs jest.mocked(useApplicationData)
![alt text](<• as jest.Mock uses Type Assertion to force TypeScript to treat a function as a Jest mock..png>)
![alt text](Feature.png)

### Typescript Partial<T>
Partial<T> is a built-in typescript type that makes every property of T optional.
```
interface User {
    id: number;
    name: string;
    email: string;
}

type PartialUser = Partial<User>;
equivalent to:
{
    id?: number;
    name?: string;
    email?: string
}
```
### Term factory
A factory is a general programming term for a function that creates or provides something. In jest it's specifically a Jest module factory; the callback Jest uses to create the mocked module. Ex. Jest.mock(‘../something’, () => {}). It’s called a factory when its role is to create and provide an object or resource-for example, a function that creates a configured database connection or a new User object. A function that simply calculates 2+2 and returns 4 usually wouldn’t be called a factory.

### In what situation does jest toMatchSnapshot() works best
It works best when the output is large, structured, and expected to stay stable, so writing assertions by hand would be tedious but you still want to alrerted when it changes.