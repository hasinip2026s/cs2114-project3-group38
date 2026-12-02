## Individual Reflection — Seongjin Nam

Throughout Project 3, I gained a better understanding of how software design affects the ability to respond to changing requirements. Our original specification focused on basic drink ordering and FIFO queue management. As the project developed, we added estimated waiting times, Hot/Iced customization, order cancellation, and order timestamps to make BrewQueue more practical and user-friendly.

At the beginning of Week 10, I understood separation of concerns mainly as organizing code into different classes. Now, I understand that it is about assigning clear responsibilities to each component and reducing unnecessary dependencies. My main contribution was developing `OrderManager` and its tests, including order management, queue integration, cancellation, and ETA calculations.

Keeping the model and view separate was particularly helpful when implementing the ETA feature. I could calculate waiting times within `OrderManager` using the existing queue without changing the internal structure of `LinkedQueue`. The view only needed to display the calculated results. This also made testing easier because the model could be tested independently of the console interface.

However, MVC sometimes felt like unnecessary overhead for a relatively small application. Adding a single menu option required changes across the controller, view, and related tests. We handled this by keeping each class focused on its responsibilities. If I were to redesign BrewQueue, I would represent drink temperature as a separate field or enum and organize drink prices and preparation times into a dedicated configuration class.

My approach to GenAI also evolved across the three projects. During Project 1, I primarily used it for implementation guidance. In Project 2, I focused more on understanding data structures, debugging, and testing. By Project 3, I used ChatGPT to assist with implementation, integration, edge-case testing, and documentation while paying greater attention to how suggested changes affected the overall architecture. Our final build passed all 85 JUnit tests, reinforcing the importance of verifying AI-assisted work rather than simply accepting generated code.

Overall, this project taught me that good software design is not just about making a program work. It is about making the program easier to understand, test, maintain, and extend when requirements change.
