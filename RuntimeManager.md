The runtime manager (class `RuntimeManager`) is mainly responsible for the status management of all nodes, and it is the part in the controller that interacts with worker nodes during the training process. 

For a specific DML application, you may want to sub-class the `RuntimeManager` class to add more control functionalities or, if the base controller is sufficient for your need, you can also just leverage it.

## Usage

Call the `Controller` instance's `set_runtime_manager()` function to bind the runtime manager to the controller.

``` Python
# controller = CustomController(dirname)
# controller.init(os.path.join(dirname, appConfig_filename))
controller.set_runtime_manager(CustomRuntimeManager(dirname))
# controller.run()
``` 

### Development

Override the function `load_actions()` to add more action listeners:

``` Python
from flask import request

class CustomRuntimeManager(RuntimeManager):

    def load_actions(self) -> None:
        # Call super to load our pre-defined action listeners (see the full list below)
        super(CustomRuntimeManager, self).load_actions()

        # Add new action listeners by registering functions to the Flask app
        @self.app.route('/foo', methods=['POST'])
        def route_foo():
            some_param = request.args.get('param_name', type=str)
            self.on_route_foo(some_param)
            return ''   # make sure to have a return value, set to '' if not needed

    # Define any function that does the work (e.g. manage and control the status of workers)
    def on_route_foo(self, some_param):
        pass
```

Note that the request contents (args, data, etc.) remains available during the execution of route function, so it is OK to delegate the process of `request` to other functions. But when finishing the execution, the files in the request will be released, so you need to manually handle it first within the route function.

Or, you can use the hooks of the pre-defined action listeners:

``` Python
# this function gets called before the end of the listener of /start
def _hook_start(self):
    super()._hook_start()
    print('This is hook start!')
    self.some_current_status = 0    # init an instance variable (basically act as global variable)
```

Note that some of the hooks have default implementations, and it is up to you to decide whether (and where) to call the `super()`.

## Functions

## Instance variables

## Pre-defined actions

### Hooks