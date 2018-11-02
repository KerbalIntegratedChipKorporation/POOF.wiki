POOF uses error numbers to indicate that non-nominal operations have occurred. Some of these errors are as innocuous as indicating that the executive loop ended prematurely because it reached the end of the list and started from the beginning, or it could be a sign of a more serious problem.

| Number | Source Controller     | Source Function | Description                                                     |
|--------|-----------------------|-----------------|-----------------------------------------------------------------|
| 0      | Any                   | Any             | Nominal                                                         |
| 1      |                       |                 | Call to a null controller                                       |
| 2      | ctrl (Any Controller) | call            | Controller does not contain the member                          |
| 3      | ctrl (Any Controller) | call            | Controller member is not a function                             |
| 4      | exec                  | loop            | Reached end of controller list                                  |
| 5      | exec                  | loop            | Encountered null controller and removed it (garbage collection) |
| 6      | exec                  | loop            | Controller is disabled                                          |