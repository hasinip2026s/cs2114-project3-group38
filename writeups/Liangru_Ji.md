## Individual Reflection — Liangru Ji

Project 3 helped me understand how a queue can be used in a real application. BrewQueue allows users to place drink orders, 
view pending orders, and complete or cancel orders.My main contribution was developing BrewQueueController, 
including the menu loop, input retry logic, and controller tests.. Through this project, 
I learned how different parts of a program need to work together.


One feature I found interesting was the estimated waiting time. 
An order’s wait time depends on the preparation times of the orders ahead of it. Its ready time also includes its own preparation time. 
This helped me understand how we could use the existing FIFO queue to support a new feature.


The MVC structure also became clearer to me. The view displays information, while the model handles orders and calculations. 
The controller connects them. Keeping these responsibilities separate helped us add features such as Hot/Iced options and 
estimated wait times while keeping the queue structure.


I also learned why checking unusual situations matters. 
Empty queues, blank names, and invalid cancellation numbers should not crash the program or damage the queue. 
Next time, I would test these cases earlier and agree on method names and expected behavior with my teammates before integration.


GenAI helped with ideas and possible test cases, but reviewing its suggestions was still necessary. Overall, 
this project taught me to think more carefully about program design and to check how changes affect the whole application.
