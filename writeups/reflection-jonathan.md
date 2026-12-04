Project 3 Individual Reflection — Jonathan Mesfin (Group 54, Hungry Hokies)
Jonathan Mesfin
1. What changed from the spec, and why?

Most of our original design carried into the final code, including the eleven classes, queue structure, fairness rule, and observer pattern. Since I wrote the model/view boundary section and system diagram, I was glad to see the design hold up.

The biggest changes came in Deliverable 4. I implemented order cancellation, which required a new CANCELLED status and methods in the queue, model, and controller. We also built a Swing GUI, although the original spec only planned terminal views. Other improvements included shared base classes to reduce duplicate code, better error reporting, and changes to view registration to support switching dining halls. Pickup remains unimplemented.

2. What does "separation of concerns" mean to you after this project?

I now understand separation of concerns as giving each class one clear responsibility. The model manages data and rules, the view handles appearance, and the controller connects user actions to the model.

A good test is how many files a change requires. Changing the fairness rule should only affect the model, while changing a label's color should only affect the view. If unrelated classes need changes, responsibilities may be too intertwined.

3. Where did keeping the model and view apart pay off?

The biggest payoff was adding the Swing GUI without changing the model. The new panels reused the same controller methods and observer interface as the terminal views.

It also made testing easier. 91 of our 137 tests run without a view or controller, allowing us to test the model independently. When I added cancellation, the status board automatically updated through the observer pattern without needing cancellation-specific code.

4. What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?

Cancellation showed that our class boundaries were mostly correct because the feature required only a queue, model, and controller change, as predicted in Deliverable 3.

However, it exposed a weakness in Order.setStatus: transitions depended on enum order, allowing invalid changes. I would instead define legal transitions explicitly with a canMoveTo() method in OrderStatus.

I would also give views a read-only model interface and separate kitchen controls into their own controller and window.

5. Where did MVC feel like overhead, and how did you handle it?

MVC felt repetitive when controller methods simply forwarded calls to the model. However, we kept them to handle exceptions and provide user-friendly messages without putting error handling in the views.

Validating input in both the controller and model also felt redundant, but the controller provides specific messages while the model protects its own correctness. We also used extra methods like getLastMessage() and lastActionSucceeded() because our controller methods returned void. Returning results directly would have been simpler.

6. How did your approach to using GenAI shift across all three projects?

In Project 1, Terminal Trials, I wrote most of my assigned code myself and used GenAI mainly for testing, debugging, and cleanup.

In Project 2, RaffleNight, we gave Claude our complete specification and let it generate nearly the entire program, tests, and README. Although the program worked, our limited review meant we understood the code less deeply.

Project 3 was a middle ground. I used GenAI to help with documentation, wrote the initial LinkedQueue and DiningHallModel stub, and then used Claude Code to generate most remaining code. I focused on checking its work against the specification and our 137 tests.

Across the three projects, I learned that GenAI works best when paired with clear specifications and thorough testing. My role shifted from primarily writing code to designing, reviewing, and verifying generated code. Our documentation of GenAI contributions also became more detailed with each project.
