# Project 3 Reflection — Hungry Hokies (Group 54)

> **Draft.** Based on our Deliverable 2 specification and the code and README
> in this repo. Edit it into your own words before submitting. Items in
> [brackets] need information that is not in the repo.

## 1. What changed from the spec, and why?

Most of our specification survived into the final code. The eleven classes, the
four `LinkedQueue<Order>` fields, the three-mobile-to-one-walk-in fairness rule,
and the observer pattern all match what we planned. The biggest additions came
in Deliverable 4. We added a `CANCELLED` status, a `remove` method on
`LinkedQueue`, and `cancelOrder` methods on both the model and the controller
for our change feature. We also built a full Swing GUI, even though the spec
only planned terminal views and listed a GUI as a stretch goal.

Other changes came from running into problems the spec had not thought
through. The spec gave `OrderController` four methods, but the kitchen buttons
needed somewhere to go, so the controller also got `startNextOrder`,
`finishOrder` and `markSoldOut`. The spec also said the controller should
"report" errors to the view without saying how, so we added `getLastMessage()`
and `lastActionSucceeded()`. The spec had each view call
`DiningHallModel.addListener(this)` directly, but with several dining halls a
view registered with one hall would miss changes after the student switched
halls. Instead, views register through the controller, which adds them to every
hall.

We also simplified the views. `KioskView` and `MobileView` were nearly
identical, so both now extend a shared `OrderFormView`, and the GUI does the
same with `OrderFormPanel`. We removed the `lineRows` and `readyRows` fields
from `StatusBoardView` so the board builds its rows from the model every time
and can never show stale data. Validation ended up happening twice: the
controller checks input first so it can show the friendly wording from our
scope doc, and the model checks again so it stays correct and testable on its
own. Finally, we added a few small helpers the spec missed, such as
`Order.getQty()`, a copy constructor for `getLast`'s "detached copy", and
`OrderHistory.getLargestOrderNum()` so new order numbers always exceed restored
ones. Pickup is still not built, which the spec already flagged.

## 2. What does "separation of concerns" mean to you after this project?

Before this project, separation of concerns sounded like "put the code in
different files." Now it means each class has one reason to change and knows
only what it needs to do its job. The model decides what is true: who is in
line, in what order, how long they will wait, and whether a cancel is allowed.
The view decides how that looks on the screen. The controller turns a button
click into one model call and turns an exception into a message the student can
read. A good test is to ask which files we would have to open to make a change.
Changing the fairness rule should touch only `DiningHallModel`, and changing a
label's color should touch only a panel. When the answer is one file, the
concerns are separated. When it is three, they are tangled.

## 3. Where did keeping the model and view apart pay off?

It paid off most when we added the GUI. We built the entire Swing interface in
Deliverable 4 without changing the model at all. The panels call the same
controller methods the terminal views use and register as `OrderListener`s the
same way. Our spec had predicted that we could replace the terminal views with
a GUI without touching the model, and that turned out to be true.

It also made testing much easier. 91 of our 137 tests, in `LinkedQueueTest`,
`OrderTest`, `MenuTest`, `OrderHistoryTest` and `DiningHallModelTest`, run with
no view or controller, and `ModelDriver` runs the whole model with no interface
at all. That let us test the fairness rule and wait times exactly, without
Swing or keyboard input. The separation helped again with the cancel feature.
Because the status board redraws from the model whenever it hears
`modelChanged()`, it dropped cancelled orders without any cancel-specific code,
and `KioskPanel`, `MobilePanel`, `Menu`, `OrderHistory` and `OrderListener` did
not change at all.

## 4. What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?

Adding cancel showed that most of our boundaries were in the right places. The
feature matched our Deliverable 3 prediction almost class by class: it needed
one new queue method, one model method and one controller method.
`getPosition` already returned 0 for any order that was not waiting, so it
needed no change, and the fairness counter did not need to change either.

It also exposed one weak spot. `Order.setStatus` allowed a status change if the
new status was the next value in the enum. We added `CANCELLED` after `READY`,
so a ready order could have been cancelled by accident. We had to treat cancel
as a special case and block any move out of `CANCELLED`. The real problem was
that the rules for legal status changes were hidden in the order of the enum
values instead of being written down.

If we started over, we would put those rules in `OrderStatus` itself, with a
method like `canMoveTo(OrderStatus next)` backed by a small table, so a new
status such as `PICKED_UP` would be one enum change instead of another special
case. We would also give views a read-only interface to the model. Right now
views get the real `DiningHallModel` from `controller.getSelectedHall()` so
they can read positions and lists, and nothing stops a view from calling
`placeOrder` on it directly. A read-only interface would make the boundary a
rule the compiler enforces instead of a team agreement. Finally, we would give
the kitchen its own controller and window, since our spec's diagram only
covered student actions and the kitchen controls ended up attached to
`OrderController`.

## 5. Where did MVC feel like overhead, and how did you handle it?

MVC felt like overhead most in the controller methods that only pass a call
through. `startNextOrder`, `finishOrder` and `markSoldOut` call the model and
record a message, and not much else. We kept them because they are where
exceptions become user-facing messages, which means the views never need their
own `try`/`catch` blocks for model errors. Checking quantity, stock and menu
items in both the controller and the model also felt redundant, but we kept
both on purpose: the model has to be correct on its own, and the controller
needs to show the exact wording from our scope doc.

Another awkward spot was getting results back to the view. The spec's
controller methods return `void`, but the view needs to know whether an order
worked and what its number is. Instead of changing the signatures, we added
`getLastMessage()`, `lastActionSucceeded()` and `getLastOrderNum()`. It works,
but it is extra state that a return value would have avoided. The observer
callback also carries no data, so every view re-reads everything after any
change. For a dining hall this is cheap, and it guarantees no view shows stale
data, so we accepted it. In Swing we also had to move each refresh onto the
event thread with `SwingUtilities.invokeLater`. Where the pattern would have
forced us to copy code, such as the nearly identical kiosk and mobile views, we
used a shared base class instead.

## 6. How did your approach to using GenAI shift across all three projects?

[Project 1: describe how we used GenAI, from the P1 GenAI note.] [Project 2:
describe how we used GenAI, from the P2 GenAI note.]

In Project 3 our approach shifted across the deliverables. For the
Deliverable 2 specification, we used GenAI for drafts that we then checked: the
short class descriptions, the class diagram from our scope doc, a first draft
of the model/view boundary write-up that we reviewed against the MVC slides in
PrairieLearn, and test cases from ChatGPT. Several sections, including data and
state, method signatures, validation and division of work, used no GenAI at
all. For Deliverable 3 we moved to Claude Code and gave it our spec and our
partial `LinkedQueue`. It wrote most of the classes and tests from the spec, and
our job became checking its code against the spec, running the tests, and
making our own edits, such as Isabella restructuring `OrderTest`. For
Deliverable 4 we gave it more specific tasks: build a Swing GUI on the existing
controller and model, and implement cancel exactly as our Deliverable 3 Next
Steps predicted. Because we had written that prediction first, we could check
whether its changes matched our design instead of accepting whatever it
produced.

Overall, we went from using GenAI to write about our design to using it to
write the code. The more code it wrote, the more our own work shifted to
specifying, predicting and verifying. A clear spec and a written prediction
were what made the generated code trustworthy. We also learned to attribute
GenAI use per file and per change rather than once for the whole project.
