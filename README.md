# android-interview-questions

1. What is JetPack Compose?
Jetpack compose is a modern toolkit designed to simplify UI development. It combines reactive programming model with the conciseness and ease of use of kotlin programming language. It is fully declarative, meaning you describe your UI by calling a series of functions that transform data into a UI hierarchy.

2. What is Reactive programming in Kotlin?
Reactive programming is a programming style where your code reacts automatically to changes in data or events instead of constantly asking for updates.

Think of it as:

“When data changes, the UI or logic updates automatically.”

This concept is very common in android (LiveData, Flow, Rxjava, StateFlow, Jetpack Compose).

3. What is Modifier in compose?
Most Compose UI elements such as Surface and Text accept an optional modifier parameter. Modifiers tell a UI element how to lay out, display, or behave within its parent layout.

4. What are standard layout elements in Compose?
Three basics standard layout elements in Compose are Column, Row and Box.

5. What is State in Compose?
In Jetpack Compose, state is any value that can change over time and causes the UI to update automatically when it changes.

6. Explain recompositing?
Recomposition is the process where Jetpack Compose re-executes composable functions when the state they depend on changes, updating only the affected parts of the UI instead of redrawing the whole screen.

7. What is mutableStateOf?
mutableStateOf is a Compose API that creates observable state. When the value of this state changes, Compose automatically recomposes the composables that read it.

8. Difference between mutableStateOf, StateFlow and LiveData?
mutableStateOf is used for local UI state in Jetpack Compose. StateFlow is a coroutine-based observable state holder used in ViewModels and is recommended for modern Android apps. LiveData is an older lifecycle-aware observable mainly used in XML-based apps but is gradually being replaced by StateFlow.

9. What is remember?
In Jetpack Compose, remember is used to store a value in the composition so that it survives recomposition and is not recreated every time the composable function runs.

10. what is rememberSaveable?
rememberSaveable works like remember but also saves the state using a Bundle so it survives configuration changes like screen rotation.









