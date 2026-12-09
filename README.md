# ITEC55 Videoke Night

### CPU Scheduling Algorithm Simulator

An interactive browser-based simulator that demonstrates **First-Come,
First-Served (FCFS)** and **Round Robin (RR)** CPU scheduling through a
videoke-night theme.

The project uses two ways to understand the same scheduling process:

-   **Story View** explains CPU scheduling through singers taking turns
    with a microphone.
-   **OS View** presents the same events using standard operating-system
    terminology.

The simulator calculates the complete schedule first, stores each moment
as a snapshot, and then lets the user play through those snapshots.

------------------------------------------------------------------------

## Table of Contents

-   [1. How the Program Works](#1-how-the-program-works)
-   [2. Scheduling Algorithms](#2-scheduling-algorithms)
-   [3. JavaScript Concepts Used](#3-javascript-concepts-used)
    -   [Java-to-JavaScript Cheat
        Sheet](#java-to-javascript-cheat-sheet)
    -   [Three JavaScript Ideas to
        Remember](#three-javascript-ideas-to-remember)
    -   [The DOM](#the-dom-document-object-model)
-   [4. Program Structure](#4-program-structure)
-   [5. Data and State](#5-data-and-state)
-   [6. The Simulation Algorithm](#6-the-simulation-algorithm)
-   [7. Snapshots and Rendering](#7-snapshots-and-rendering)
-   [8. Scheduling Metrics](#8-scheduling-metrics)
-   [9. User Controls and Event
    Handlers](#9-user-controls-and-event-handlers)
-   [10. Main Functions Reference](#10-main-functions-reference)
-   [11. Important JavaScript Methods](#11-important-javascript-methods)
-   [12. Notes for Understanding the
    Code](#12-notes-for-understanding-the-code)

------------------------------------------------------------------------

## 1. How the Program Works

The program is divided into three main responsibilities:

  -----------------------------------------------------------------------
  Part                                Responsibility
  ----------------------------------- -----------------------------------
  `simulate()`                        Runs the scheduling algorithm from
                                      time `0` until every process is
                                      finished.

  `render()`                          Displays the snapshot for the
                                      currently selected time. It does
                                      not perform scheduling.

  Event handlers                      Respond to buttons and input
                                      changes by moving the timeline or
                                      recalculating the simulation.
  -----------------------------------------------------------------------

### Think of it like a recorded video

1.  `simulate()` records the whole schedule.
2.  Each saved snapshot represents one moment in the simulation.
3.  `T` is the playhead --- the current time being viewed.
4.  `render()` draws the snapshot at time `T`.
5.  The controls move `T` forward or backward, or run `simulate()` again
    when the input data changes.

**Important:** The scheduling logic and the screen display are separate.
This makes the program easier to understand and maintain.

------------------------------------------------------------------------

## 2. Scheduling Algorithms

The simulator supports two CPU scheduling algorithms.

### First-Come, First-Served (FCFS)

FCFS gives the CPU to the process that arrived first among the processes
waiting in the ready queue.

-   The process keeps the CPU until it finishes.
-   It does not get interrupted just because another process arrives.
-   In this program, FCFS is represented by a very large time quantum
    (`999`). This effectively allows a process to finish its burst
    before its turn expires.

### Round Robin (RR)

Round Robin gives each process a limited amount of CPU time called a
**time quantum**.

-   The process at the front of the ready queue gets the CPU.
-   It can run for up to the selected quantum.
-   If it finishes, it leaves the system.
-   If it does not finish, it goes to the back of the ready queue.
-   The next process at the front gets its turn.

### Videoke-night analogy

  CPU Scheduling   Videoke Night
  ---------------- ------------------------------------------
  Process          Singer
  CPU              Microphone
  Burst time       Total song length
  Arrival time     Sign-up time
  Ready queue      Waiting line
  Time quantum     Maximum microphone time per turn
  Context switch   Passing the microphone to another singer
  CPU idle         Nobody is waiting to sing

Both algorithms use the same simulation function. The main difference is
how long a process is allowed to keep the CPU before it must give
another process a turn.

------------------------------------------------------------------------

## 3. JavaScript Concepts Used

This section highlights JavaScript syntax and concepts that may look
different if you are more familiar with Java.

### Java-to-JavaScript Cheat Sheet

  ----------------------------------------------------------------------------------------
  Java                             JavaScript                      Explanation
  -------------------------------- ------------------------------- -----------------------
  `int x = 5;`                     `let x = 5;`                    JavaScript variables do
                                                                   not need an explicitly
                                                                   declared type.

  `String s = "hi";`               `let s = "hi";`                 The value determines
                                                                   its type.

  `final int MAX = 5;`             `const MAX = 5;`                The variable cannot be
                                                                   reassigned.

  `ArrayList<Integer> list`        `let arr = [];`                 A regular JavaScript
                                                                   array.

  `list.add(x)`                    `arr.push(x)`                   Adds an item to the
                                                                   end.

  `list.remove(0)` /               `arr.shift()`                   Removes and returns the
  `Queue.poll()`                                                   first item.

  `list.remove(index)`             `arr.splice(index, 1)`          Removes an item at a
                                                                   specific index.

  `list.size()`                    `arr.length`                    Gets the array length.
                                                                   `length` is a property,
                                                                   not a method.

  `list.indexOf(x)`                `arr.indexOf(x)`                Returns the item's
                                                                   index, or `-1` if it is
                                                                   missing.

  `list.subList(0, n)`             `arr.slice(0, n)`               Returns part of an
                                                                   array without changing
                                                                   the original.

  Java object with fields          `{ name: 'P1', burst: 5 }`      An object literal.

  `p.getName()`                    `p.name`                        Reads an object's
                                                                   property directly.

  `HashMap<String, String>`        `{ key: 'value' }`              An object can store
                                                                   key-value pairs.

  Stream `filter(...).count()`     `arr.filter(x => ...).length`   Filters items, then
                                                                   counts the results.

  Stream `map(...)`                `arr.map(x => ...)`             Transforms each item.

  `list.forEach(...)`              `arr.forEach(x => ...)`         Runs a function for
                                                                   each item.

  `(a, b) -> a + b`                `(a, b) => a + b`               Arrow functions are
                                                                   similar to Java
                                                                   lambdas.

  `String.format("Hi %s", name)`   `` `Hi ${name}` ``              Template literals
                                                                   insert values into
                                                                   strings.

  `cond ? a : b`                   `cond ? a : b`                  The ternary operator
                                                                   works the same way.

  `x == y`                         `x === y`                       Prefer strict equality
                                                                   in JavaScript.
  ----------------------------------------------------------------------------------------

> **Remember:** JavaScript uses `===` for strict equality. The `==`
> operator can convert values before comparing them.

### Three JavaScript Ideas to Remember

#### 1. `var`, `let`, and `const`

-   `let` and `const` are block-scoped, similar to local variables
    inside Java blocks.
-   `var` is function-scoped rather than block-scoped.
-   `const` prevents reassignment of the variable. It does not
    automatically make an array or object immutable.

The `simulate()` function in this project uses `var` in several places,
while other parts of the script use `let` and `const`.

#### 2. Truthy and falsy values

JavaScript conditions can evaluate values other than `true` or `false`.

Common falsy values include:

-   `0`
-   `''` (empty string)
-   `null`
-   `undefined`
-   `NaN`

Most other values are truthy.

This explains expressions such as:

``` javascript
if (timer) {
    // Runs when timer has a truthy value.
}
```

and:

``` javascript
const result = T ? busy / T * 100 : 0;
```

The ternary expression returns `0` when `T` is `0`, avoiding division by
zero.

#### 3. Functions are values

JavaScript functions can be:

-   Stored in variables.
-   Passed as arguments to other functions.
-   Assigned as button click handlers.
-   Written as arrow functions.

This is similar to using lambdas and method references in Java.

### The DOM (Document Object Model)

The browser turns the HTML page into objects that JavaScript can access
and modify.

-   `document` represents the web page.
-   `document.getElementById('algo')` finds an element by its ID.
-   `element.textContent` reads or changes the text inside an element.
-   `element.innerHTML` reads or changes the HTML inside an element.

Changing an element's properties changes what the user sees on the page.
This is conceptually similar to updating a Swing or JavaFX component.

The project uses this helper:

``` javascript
const $ = id => document.getElementById(id);
```

Instead of repeatedly writing `document.getElementById('algo')`, the
code can use:

``` javascript
$('algo')
```

------------------------------------------------------------------------

## 4. Program Structure

The JavaScript file is organized into four main parts.

  -----------------------------------------------------------------------
  Section                             Main purpose
  ----------------------------------- -----------------------------------
  **1. Data**                         Stores labels, colors, user inputs,
                                      and program state.

  **2. Algorithm**                    Calculates the complete scheduling
                                      timeline.

  **3. Draw the Screen**              Displays the selected snapshot and
                                      its metrics.

  **4. Buttons**                      Handles playback, navigation, and
                                      input changes.
  -----------------------------------------------------------------------

The overall flow is:

``` text
User input
    |
    v
simulate()
    |
    v
Build process records
    |
    v
Run scheduling loop
    |
    v
Save snapshots
    |
    v
render()
    |
    v
Update the page
```

When the user changes scheduling settings or process data, the program
recalculates the simulation and returns the timeline to time `0`.

------------------------------------------------------------------------

## 5. Data and State

### Color list --- `COL`

``` javascript
const COL = [
    '#6c5ce7', '#e5484d', '#2a9d6f', '#d98e04',
    '#2a7de1', '#e8590c', '#0f9ab0', '#d6336c'
];
```

The array contains eight colors. Each process receives a color based on
its index:

``` javascript
singer.color = COL[i % 8];
```

The modulo operator (`%`) makes the colors repeat after every eight
processes.

### Labels --- `WD`

`WD` is an object containing the wording used in both views.

-   `WD.story` contains videoke-themed labels.
-   `WD.os` contains operating-system terminology.

Both objects use the same keys, but their displayed wording is
different.

  Key       Story View             OS View
  --------- ---------------------- ------------------
  `proc`    Singer                 Process
  `arr`     Sign-up time           Arrival time
  `bur`     Song length            Burst time
  `fin`     Done at                Completion
  `tat`     Sign-up to last note   Turnaround
  `wt`      Time in line           Waiting
  `rt`      Wait for first turn    Response
  `sw`      Mic passes             Context switches
  `util`    Mic utilization        CPU utilization
  `q`       Mic time per turn      Time quantum
  `queue`   Waiting line           Ready queue
  `cpu`     The mic                CPU

The selected view determines which set of labels is displayed.

### Input rows --- `rows`

``` javascript
let rows = [
    [0, 5],
    [1, 3],
    [2, 4],
    [4, 2]
];
```

Each inner array represents one process:

``` text
[arrival time, burst time]
```

For example, `[0, 5]` means that the process arrives at time `0` and
requires `5` time units to finish.

### Global program state

``` javascript
let view = 'story',
    T = 0,
    sim,
    timer = null;
```

  -----------------------------------------------------------------------
  Variable                            Purpose
  ----------------------------------- -----------------------------------
  `view`                              Determines whether Story View or OS
                                      View is active.

  `T`                                 Current time shown by the timeline.

  `sim`                               Stores the result returned by
                                      `simulate()`.

  `timer`                             Stores the playback timer ID, or
                                      `null` when playback is stopped.
  -----------------------------------------------------------------------

### Helper function --- `clamp()`

``` javascript
const clamp = (v, lo, hi) =>
    Math.max(lo, Math.min(hi, parseInt(v) || lo));
```

`clamp()` keeps an input within a minimum and maximum value.

Examples:

``` javascript
clamp('15', 1, 10);   // 10
clamp('abc', 1, 10);  // 1
```

`parseInt()` converts text into an integer. If the result is invalid or
`0`, the expression uses the lower limit.

------------------------------------------------------------------------

## 6. The Simulation Algorithm

### What `simulate()` returns

The `simulate()` function calculates the schedule and returns an object
containing:

  -----------------------------------------------------------------------
  Property                            Description
  ----------------------------------- -----------------------------------
  `P`                                 Array of process records.

  `snaps`                             Array of snapshots, one for each
                                      time unit plus the final state.

  `total`                             Total time needed to finish all
                                      processes.
  -----------------------------------------------------------------------

### Step 1 --- Read the selected algorithm

The function reads the algorithm dropdown.

-   `FCFS` uses a quantum of `999`, which effectively allows a process
    to finish without being interrupted.
-   `RR` reads the user's selected quantum and limits it to the range
    `1` to `10`.

### Step 2 --- Create process records

For every input row, the program creates a process object with these
properties:

  Property    Meaning
  ----------- --------------------------------------
  `name`      Process name, such as `P1`.
  `color`     Color assigned to the process.
  `arrival`   Arrival time.
  `burst`     Total CPU time required.
  `left`      Remaining CPU time.
  `first`     First time the process gets the CPU.
  `end`       Completion time.

The `first` and `end` properties start as `null` because those events
have not happened yet.

### Step 3 --- Initialize simulation state

The algorithm creates the variables needed to track the schedule:

  Variable     Purpose
  ------------ ----------------------------------------------------
  `snaps`      Stores the timeline snapshots.
  `queue`      Stores processes waiting for the CPU.
  `current`    Process currently using the CPU.
  `time`       Current simulation time.
  `used`       Time already used during the current quantum.
  `finished`   Number of completed processes.
  `lastName`   Name of the process that used the CPU previously.
  `passes`     Number of context switches counted by the program.

### Step 4 --- Repeat until all processes finish

The main loop is:

``` javascript
while (finished < P.length) {
    // Scheduling steps happen here.
}
```

Each loop represents one time unit.

#### 4.1 Add newly arrived processes

The algorithm checks every process. If its arrival time matches the
current time, it is added to the back of the ready queue.

``` javascript
if (P[p].arrival == time) {
    queue.push(P[p]);
}
```

#### 4.2 Check whether a Round Robin turn has expired

If a process is currently running and has used its full quantum, it is
returned to the back of the queue.

``` javascript
if (current != null && used == quantum) {
    queue.push(current);
    current = null;
}
```

The process is not returned to the queue if it has already finished.

For FCFS, the large quantum means this condition will not normally
interrupt a process.

#### 4.3 Give the CPU to the next process

If the CPU is free and the queue is not empty, the process at the front
receives the CPU.

``` javascript
if (current == null && queue.length > 0) {
    current = queue.shift();
    used = 0;
}
```

`shift()` removes and returns the first item in the array.

The program also checks whether the CPU has changed from one process to
another. If so, it increases the context-switch counter.

#### 4.4 Handle idle time

If no process is running, the CPU is idle.

The program also clears `lastName` during idle time. This means that the
next process after an idle period is not counted as a context switch by
this implementation.

#### 4.5 Save a snapshot

Before running the next unit of work, the program saves the current
state.

A snapshot contains:

  Property   Description
  ---------- -----------------------------------------------------------
  `run`      Index of the running process, or `-1` if the CPU is idle.
  `queue`    Process indexes in the ready queue, in order.
  `left`     Remaining time for every process at this moment.
  `why`      Explanation messages for Story View and OS View.
  `sw`       Context-switch count at this moment.

The program saves process indexes and copies of the remaining-time
values instead of storing the changing queue directly. This preserves
the state of each moment.

#### 4.6 Run one time unit

If a process is running:

1.  Record its first execution time if it has not run before.
2.  Decrease its remaining time by `1`.
3.  Increase the time used in the current turn.
4.  Remember its name as the last process to use the CPU.
5.  If its remaining time reaches `0`, record its completion time and
    mark it as finished.

The completion time is `time + 1` because the process finishes at the
end of the current time unit.

If nobody is running, the time unit is idle.

Finally, the simulation clock increases by one:

``` javascript
time = time + 1;
```

### Step 5 --- Save the final snapshot

After all processes finish, the program adds one extra snapshot
representing the final state.

This allows the slider and Step button to reach the completed state,
even though that final snapshot is not another unit of CPU work.

------------------------------------------------------------------------

## 7. Snapshots and Rendering

### Why snapshots are used

The simulation is calculated before playback begins. Instead of running
the scheduling algorithm every time the user presses a button, the
program displays a previously saved snapshot.

This separates two responsibilities:

-   `simulate()` decides what happens.
-   `render()` displays what has already happened.

### What `render()` does

The `render()` function reads the snapshot at index `T`:

``` javascript
const s = sim.snaps[T];
```

It then updates the page.

Its main responsibilities are:

1.  **Update labels** --- selects Story View or OS View wording.
2.  **Update the timeline** --- sets the slider and clock text.
3.  **Update statistic cards** --- displays registered, completed, and
    context-switch counts, plus utilization.
4.  **Update the results table** --- displays metrics for completed
    processes.
5.  **Update the execution monitor** --- shows the currently running
    process.
6.  **Update the ready queue** --- displays processes waiting for the
    CPU.
7.  **Update the explanation box** --- shows why a scheduling decision
    happened.
8.  **Update the Gantt chart** --- displays the timeline up to the
    selected time.

`render()` does not choose which process runs. That decision has already
been made by `simulate()`.

------------------------------------------------------------------------

## 8. Scheduling Metrics

The simulator calculates the following metrics.

### Completion Time (CT)

The time when a process finishes.

In the program:

``` javascript
current.end = time + 1;
```

### Turnaround Time (TAT)

The total time from a process's arrival until its completion.

\[ TAT = Completion Time - Arrival Time \]

### Waiting Time (WT)

The total time a process spends waiting in the ready queue.

\[ WT = Turnaround Time - Burst Time \]

### Response Time (RT)

The time from a process's arrival until it first gets the CPU.

\[ RT = First Execution Time - Arrival Time \]

### CPU Utilization

The percentage of elapsed time during which the CPU was busy.

\[ CPU Utilization = `\frac{Busy\ Time}{Elapsed\ Time}`{=tex}
`\times 100`{=tex} \]

At time `0`, the program displays `0%` to avoid dividing by zero.

### Average metrics

At the end of the simulation, the program calculates:

\[ Average TAT = `\frac{Total\ TAT}{Number\ of\ Processes}`{=tex} \]

\[ Average WT = `\frac{Total\ WT}{Number\ of\ Processes}`{=tex} \]

\[ Average RT = `\frac{Total\ RT}{Number\ of\ Processes}`{=tex} \]

The results table only displays a process's completion-based metrics
after that process has finished. The totals and averages appear when the
entire schedule is complete.

------------------------------------------------------------------------

## 9. User Controls and Event Handlers

The controls change the selected time, start or stop playback, or update
the input data.

  -----------------------------------------------------------------------
  Control                 Function                What it does
  ----------------------- ----------------------- -----------------------
  Start                   `play()`                Starts automatic
                                                  playback.

  Pause                   `stop()` and `render()` Stops playback and
                                                  refreshes the display.

  Step                    Inline event handler    Moves forward by one
                                                  time unit.

  Reset                   Inline event handler    Returns to time `0`.

  Timeline slider         `go()`                  Jumps to the selected
                                                  time.

  View toggle             Inline event handler    Switches between Story
                                                  View and OS View.

  Add process             Inline event handler    Adds a default process,
                                                  up to the limit of
                                                  eight.

  Remove process          `del()`                 Removes a process, as
                                                  long as at least one
                                                  remains.

  Algorithm dropdown      `sync()`                Recalculates the
                                                  schedule when the
                                                  algorithm changes.

  Quantum input           `sync()`                Recalculates the
                                                  schedule when the
                                                  quantum changes.
  -----------------------------------------------------------------------

### Playback behavior

The `play()` function uses `setInterval()` to increase `T` every `800`
milliseconds.

The timer stops when the simulation reaches its final time.

The `stop()` function uses `clearInterval()` to cancel the timer and
sets `timer` back to `null`.

### Input changes

When the user edits an arrival time, burst time, algorithm, or quantum,
the program calls `sync()`.

The `sync()` function:

1.  Stops playback.
2.  Runs `simulate()` again.
3.  Resets `T` to `0`.
4.  Calls `render()` to display the updated simulation.

This ensures that the timeline always matches the latest input values.

------------------------------------------------------------------------

## 10. Main Functions Reference

  -----------------------------------------------------------------------
  Function                            Purpose
  ----------------------------------- -----------------------------------
  `$(id)`                             Finds an HTML element using its ID.

  `clamp(v, lo, hi)`                  Keeps a number within a specified
                                      range.

  `simulate()`                        Calculates the complete scheduling
                                      timeline and returns the results.

  `render()`                          Displays the snapshot selected by
                                      `T`.

  `drawRows()`                        Rebuilds the process input table.

  `stop()`                            Stops the playback timer.

  `sync()`                            Recalculates the simulation and
                                      returns the timeline to the
                                      beginning.

  `edit(k, c, v)`                     Updates a process input value.

  `del(k)`                            Removes a process from the input
                                      list.

  `go(k)`                             Jumps to a specific time in the
                                      simulation.

  `play()`                            Starts automatic timeline playback.
  -----------------------------------------------------------------------

### Startup sequence

At the bottom of the script, the program runs:

``` javascript
drawRows();
sync();
```

This builds the initial input table, calculates the first schedule, and
displays the initial screen.

------------------------------------------------------------------------

## 11. Important JavaScript Methods

These are some of the methods used throughout the program.

  -----------------------------------------------------------------------
  Method or property                  What it does
  ----------------------------------- -----------------------------------
  `push(item)`                        Adds an item to the end of an
                                      array.

  `shift()`                           Removes and returns the first array
                                      item.

  `splice(index, 1)`                  Removes one item at a specified
                                      index.

  `slice(start, end)`                 Copies a portion of an array.

  `indexOf(item)`                     Finds an item's index.

  `map(callback)`                     Creates a new array by transforming
                                      each item.

  `filter(callback)`                  Creates a new array containing only
                                      matching items.

  `forEach(callback)`                 Runs a function for each item.

  `reduce(callback, initialValue)`    Combines array items into one
                                      result.

  `join(separator)`                   Combines array items into a string.

  `toFixed(2)`                        Formats a number to two decimal
                                      places and returns a string.

  `parseInt(value)`                   Parses text as an integer.

  `Math.min(a, b)`                    Returns the smaller value.

  `Math.max(a, b)`                    Returns the larger value.

  `setInterval(callback, ms)`         Repeatedly runs a function at a
                                      time interval.

  `clearInterval(id)`                 Stops an interval created by
                                      `setInterval()`.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Notes for Understanding the Code

-   **`P` and `p` are different variables.** JavaScript is
    case-sensitive. `P` stores the process list, while `p` is used as a
    loop counter.
-   **Array `length` is a property.** Use `P.length`, not `P.length()`.
-   **`shift()` removes from the front.** This is why the array can act
    as a ready queue.
-   **`push()` adds to the back.** This is used when processes arrive or
    when an unfinished Round Robin process returns to the queue.
-   **`null` represents an intentionally empty value.** For example,
    `current = null` means no process is currently using the CPU.
-   **`-1` represents no running process in a snapshot.** It is used
    because valid array indexes are not negative.
-   **`innerHTML` inserts HTML.** The program uses it to build parts of
    the interface, while `textContent` is used for plain text.
-   **The final snapshot is not a CPU time unit.** It represents the
    state after all processes have completed.

------------------------------------------------------------------------

## Project Summary

The main idea behind this project is to simulate CPU scheduling
separately from displaying it.

`simulate()` calculates what happens and stores the results. `render()`
uses those saved results to display the selected moment. The controls
let the user move through the timeline without recalculating the
schedule every time.

The videoke theme makes the scheduling concepts easier to follow, while
OS View connects the analogy to the terminology used in operating
systems.
