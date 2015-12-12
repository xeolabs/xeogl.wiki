When a xeoEngine component needs to perform some non-trivial task, such as generating some geometry or a matrix, it will push the task to a FIFO queue for execution on the next frame. On each frame, xeoEngine pops and executes as many tasks as possible, within a per-frame time budget, leaving behind in the queue any tasks that didn’t get a chance to run within the budget, to be processed on subsequent frames. 

Care was taken when setting the size of the time budget. When too small, the task queue tends to grow large with the backlog of tasks, and interactivity gets sluggish with all the late processing. When too big, the FPS will stutter whenever there is a surge of tasks and xeoEngine attempts to execute too many of them on each frame.     

Tasks may be scheduled on xeoEngine using the ````scheduleTask```` method, like so:

````Javascript
 var callback = function() { ... }; // Callback to perform the task
 var scope = this; // Scope on which to execute the callback

 XEO.scheduleTask(callback, scope);
````

Using this public API method, the application layer can push its own tasks to the task queue, if desired, to have them executed within the per-frame time budget, alongside as the xeoEngine components' tasks.