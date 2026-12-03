## Individual Reflection — Liangru Ji
Project 3 helped me understand how user input connects to the rest of a program. My main responsibility was developing BrewQueueController, including the menu loop and input retry logic, along with its tests. This helped me see how the controller connects the view and model in MVC.

One challenge was handling invalid input. If a user entered an incorrect menu option or an invalid value, the program needed to let them try again without crashing. I learned to think about different user actions instead of only following the normal ordering process.

As we added Hot/Iced options and estimated waiting times, the controller needed to connect these features to the menu. Keeping order calculations in the model and display tasks in the view made the controller easier to follow. However, these changes still required clear communication about method names and expected results.

Testing the controller with scripted input helped me check sequences of actions, including mistakes followed by valid input. Next time, I would plan these test cases earlier and test with the other components more frequently.

GenAI was useful for discussing code structure and possible test cases. I still needed to review its suggestions and check that they matched our program. Overall, this project helped me become more careful about input handling and understand the importance of clear responsibilities in teamwork.
