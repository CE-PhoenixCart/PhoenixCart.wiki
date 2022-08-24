Hooks are invoked by the core code as `$hooks->cat('action');` (replace action as appropriate).  To respond, a hook listens for the action to be called.  This is sometimes called a Publish/Subscribe model.  The listener functions are the subscribers.  And each `call` or `generate` publishes to all subscribers.  

File-based hooks do this with methods named `listen_action` (again replace action with the actual label).  E.g. a file-based system hook would be `listen_startApplication`.  A database hook listens for the defined hooks_action.  

You may need to say `$hooks`, `$GLOBALS['hooks']`, `$admin_hooks`, or `$GLOBALS['admin_hooks']` depending on where you are.  

## See also

[[Hooks]]