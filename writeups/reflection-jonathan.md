# Project 3 Individual Reflection — Jonathan Mesfin (Group 54, Hungry Hokies)

> **Draft.** Based on our Deliverable 2 specification and the code, commit
> history and READMEs of Projects 1, 2 and 3. Edit it into your own words
> before submitting.

## 1. What changed from the spec, and why?

Most of our specification survived into the final code. The eleven classes, the
four `LinkedQueue<Order>` fields, the three-mobile-to-one-walk-in fairness rule,
and the observer pattern all match what we planned. I wrote the model/view
boundary section and the system diagram in the spec, so it was satisfying to
see that design hold up. The biggest additions came in Deliverable 4, where I
added our change feature, cancelling a waiting order. That meant a `CANCELLED`
status, a `remove` method on `LinkedQueue`, and `cancelOrder` methods on both
the model and the controller. We also built a full Swing GUI, even though the
spec only planned terminal views and listed a GUI as a stretch goal.

Other changes came from problems the spec had not thought through. The spec
gave `OrderController` four methods, but the kitchen buttons needed somewhere
to go, so it also got `startNextOrder`, `finishOrder` and `markSoldOut`. The
spec said the controller should "report" errors to the view without saying
how, so we added `getLastMessage()` and `lastActionSucceeded()`. My own section
of the spec had each view call `DiningHallModel.addListener(this)` directly,
but I had not considered multiple halls. A view registered with one hall would
miss changes after the student switched halls, so views now register through
the controller, which adds them to every hall.

We also simplified the views. `KioskView` and `MobileView` were nearly
identical, so both now extend a shared `OrderFormView`, and the GUI does the
same with `OrderFormPanel`. In Deliverable 4 I removed the `lineRows` and
`readyRows` fields from `StatusBoardView` so the board builds its rows from the
model every time and can never show stale data. Validation ended up happening
twice: the controller checks input first to show the friendly wording from our
scope doc, and the model checks again so it stays correct on its own. Finally,
the classes I worked on, `Menu` and `OrderHistory`, needed small helpers the
spec missed, such as `Menu.find()` and `OrderHistory.getLargestOrderNum()`, so
new order numbers always exceed restored ones. Pickup is still not built.

## 2. What does "separation of concerns" mean to you after this project?

Before this project, separation of concerns sounded to me like "put the code in
different files." Now I think of it as each class having one reason to change
and knowing only what it needs to do its job. The model decides what is true:
who is in line, in what order, how long they will wait, and whether a cancel is
allowed. The view decides how that looks on the screen. The controller turns a
button click into one model call and turns an exception into a message the
student can read. The test I use now is to ask which files I would have to open
to make a change. Changing the fairness rule should touch only
`DiningHallModel`, and changing a label's color should touch only a panel. When
the answer is one file, the concerns are separated. When it is three, they are
tangled.

## 3. Where did keeping the model and view apart pay off?

It paid off most when we added the GUI. We built the entire Swing interface in
Deliverable 4 without changing the model at all. The panels call the same
controller methods the terminal views use and register as `OrderListener`s the
same way. In my model/view boundary section of the spec, I wrote that we could
replace the terminal views with a GUI without touching the model, and that
turned out to be true.

It also made testing much easier. 91 of our 137 tests, in `LinkedQueueTest`,
`OrderTest`, `MenuTest`, `OrderHistoryTest` and `DiningHallModelTest`, run with
no view or controller, and `ModelDriver` runs the whole model with no interface
at all. That let us test the fairness rule and wait times exactly, without
Swing or keyboard input. I saw the payoff again when I added cancel. Because
the status board redraws from the model whenever it hears `modelChanged()`, it
dropped cancelled orders without me writing any cancel-specific code for it,
and `KioskPanel`, `MobilePanel`, `Menu`, `OrderHistory` and `OrderListener` did
not change at all.

## 4. What did adding your D4 feature reveal about your design — and what would you draw differently if you started over?

Adding cancel showed me that most of our boundaries were in the right places.
The feature matched our Deliverable 3 prediction almost class by class: it
needed one new queue method, one model method and one controller method.
`getPosition` already returned 0 for any order that was not waiting, so it
needed no change, and the fairness counter did not need to change either.

It also exposed one weak spot that surprised me. `Order.setStatus` allowed a
status change if the new status was the next value in the enum. I added
`CANCELLED` after `READY`, so a ready order could have been cancelled by
accident. I had to treat cancel as a special case and block any move out of
`CANCELLED`. The real problem was that the rules for legal status changes were
hidden in the order of the enum values instead of being written down.

If I started over, I would put those rules in `OrderStatus` itself, with a
method like `canMoveTo(OrderStatus next)` backed by a small table, so a new
status such as `PICKED_UP` would be one enum change instead of another special
case. I would also redraw my system diagram to give views a read-only interface
to the model. Right now views get the real `DiningHallModel` from
`controller.getSelectedHall()` so they can read positions and lists, and
nothing stops a view from calling `placeOrder` on it directly. A read-only
interface would make the boundary a rule the compiler enforces instead of a
team agreement. Finally, I would give the kitchen its own controller and
window. My diagram only covered student actions, so the kitchen controls ended
up attached to `OrderController`.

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
data, so I thought it was worth it. In Swing we also had to move each refresh
onto the event thread with `SwingUtilities.invokeLater`. Where the pattern
would have forced us to copy code, such as the nearly identical kiosk and
mobile views, we used a shared base class instead.

## 6. How did your approach to using GenAI shift across all three projects?

In Project 1, Terminal Trials, we used GenAI mainly for test cases. I wrote my
parts of the game by hand over about two weeks: the `Player` class, the
`Goblin` and `Zombie` subclasses and their constructors, methods in the `Game`
class, the upgrade method, enemy balancing, and the fix for the game not ending
when the player died while fleeing. A teammate used AI to generate the
`BossTest` class. On the last day, I used Claude Code to fix the test suite
and to clean up errors and bugs in our game logic. In the process it also
rebalanced combat, limited fleeing, hardened input handling, and wrote the
README. GenAI was a testing and cleanup tool for a game we had already built
ourselves.

In Project 2, RaffleNight, I swung to the other extreme. We wrote a full
specification first, with the class design, UML, a method table with Big-O,
where validation lives, and a test plan. I gave that whole spec to Claude, and
it generated the Java source, the JUnit tests, and a draft of the README in one
go. It also flagged the places where the spec was ambiguous or where it had to
depart from it. Our review was fairly light: each of us read over one or two
generated classes, and we ran the program to see that it worked. I revised the
README and filled in its gaps. Looking back, the code worked, but we
understood it less deeply than code we had written ourselves.

In Project 3 my approach shifted across the deliverables. For the
Deliverable 2 specification, I used GenAI to generate a class diagram from our
scope document and a first draft of the model/view boundary write-up. I then
reviewed and revised both, checking the boundary section against the MVC
slides in PrairieLearn. At that stage GenAI was helping me write about the
design, and I was still doing the design thinking myself.

For Deliverable 3 I wrote the first version of `LinkedQueue` and a stub of
`DiningHallModel` myself, then moved to Claude Code. I gave it our spec and my
partial `LinkedQueue`, and it wrote most of the classes and tests from the
spec. My job became checking its code against the spec and running the tests.
For Deliverable 4 I gave it more specific tasks: build a Swing GUI on the
existing controller and model, and implement cancel exactly as our
Deliverable 3 Next Steps predicted. Because we had written that prediction
first, I could check whether its changes matched our design instead of
accepting whatever it produced.

Across the three projects, I went from writing the code myself and using
GenAI to clean it up, to letting GenAI write almost everything from a spec, to
a middle ground in Project 3. There, I still wrote some parts first, and I
checked the generated code much more carefully. The difference from Project 2
was that we wrote a prediction of what each change should touch before asking
for it, and we had 137 tests to prove the code did what the spec said. The more
code GenAI wrote, the more my own work shifted to specifying, predicting and
verifying. I learned that a clear spec and a way to check the output are what
make generated code trustworthy. Our attribution also became more precise:
Project 1's README had no GenAI note, Project 2 had one per file, and
Project 3 recorded it per file and per change.
