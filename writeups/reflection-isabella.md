# Individual Reflection — Hungry Hokies

Isabella Zhang | CS 2114 | Group 54

Most of our original specification stayed in place, but we added a Swing GUI and the ability to cancel waiting orders. The GUI was originally a stretch goal; building it gave us a clearer way to demonstrate ordering, kitchen actions, and status updates. Cancellation was our D4 change feature and required a new CANCELLED status, a queue removal method, and cancellation methods in the model and controller. We also changed how views register for updates. Registering with only one dining hall would miss changes after switching halls, so the controller now registers views with every hall.

In Week 10, I mostly understood separation of concerns as keeping the model, view, and controller in different classes. Now I think more about which part of the program should own a decision. The model should decide whether an order can change status, while the view should display the result. This became clearer when I expanded and restructured OrderTest. I added a test that tries to move an order directly from WAITING to READY, checks that an exception is thrown, and confirms that the status stays WAITING. That showed me that rejecting a request also means protecting the original state.

MVC helped because those tests could run without opening the GUI. It also let our group add the Swing interface without changing the model. The status board was another useful example: when an order was cancelled, the board refreshed from the model and stopped showing it. It did not need its own rule for deciding whether cancellation was allowed.

MVC also made simple actions take more steps. A request passes from the view to the controller to the model, and then the view needs a message describing the result. Our void controller methods required extra getters for success, messages, and order numbers. Since I worked on the method signatures in the specification, I would consider returning a result directly next time. I would also make legal status transitions explicit instead of relying on enum order. Adding CANCELLED showed how that shortcut could allow an unintended transition. I now judge the design by whether a change stays with the classes responsible for it and whether I can test the behavior independently.

*GenAI note: ChatGPT helped draft and organize this reflection using the project specification, README, and code.*
