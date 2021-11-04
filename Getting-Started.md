## Workflow overview

Prepare roles, neural networks, datasets >> Define test environment >> Run it >> Collect result.

## Run an example

Here we take Gossip Learning for example and take you through the steps of running DML on your own environment.

1. The only thing to do in Worker is to run `worker_agent.py` with python3 (__root privileges__ recommended). We need to
mount NFS and install Python packages via `python3-pip` which require root privileges.
2. All the following operations should be completed in the Controller.
3. Modify `controller/appConfig-gl.yml` to define your test environment. See `controller/appConfig-template.yml` for
instructions.
4. Modify `controller/dml_tool/gl_dataset.json` to define the data used by each node.
5. Modify `controller/dml_tool/gl_structure.json` to define the DML structure of each node. See
`controller/dml_tool/README.md` for more.
6. Run `controller/gl_run_new.py` with python3 __with root privileges__ and keep it running on a terminal (called
Term).
   * Note that `sudo python3` and `python3` may result in different Python environments, especially when using a virtual
   environment where you should probably run without sudo.
   * If you need to run without sudo, you will need to enter sudo password when needed. Pay attention to the terminal
   output to prevent a password timeout.
7. In path `controller/dml_tool`:
    1. Run command `python3 dataset_conf.py -f gl_dataset.json` to generate dataset conf files;
    2. Run command `python3 conf_generator.py -f gl_structure.json -p 4444 gl_structure_conf_new.GlConfGenerator` to
    generate DML structure conf files. (`4444` corresponds to the dmlPort in appConfig file.)
8. Run command `curl localhost:3333/conf?type=1` to send those dataset conf files to each node. Wait until all nodes
have received the dataset conf file.
9. Run command `curl localhost:3333/conf?type=2` to send those DML structure files to each node. Wait until all nodes
have received the structure conf file.
10. When a `tc finish` is displayed on the Term, you are ready to move on.
11. Run command `curl localhost:3333/start` to start all nodes.
12. When there is no node _Gossip_, run command `curl localhost:3333/finish` to stop all nodes and collect result files.

## Construct an experiment

You can easily create your own experiment by copying one of the examples or the template files, and modify on those
files.

### Step 1: Prepare roles

You first need to prepare all the roles for an experiment. Each node (physical or emulated) will act as one of them.
We provide a base `Role` class for you to inherit. See `dml_app/role_template.py` for a template of role definition.

Basically, a role performs actions on receiving HTTP requests. When a role is deployed onto the node, it will run an
Flask app. There are several pre-defined actions such as Docker heartbeat, loading datasets and sending logs. These
actions are initialized (loaded) automatically when `Role.load_actions()` is called. You typically want to
define your own by overriding `load_actions()` of `Role` and adding your own routes. When you do this make sure to call the `super()` first or the pre-defined actions will not be loaded.

Additionally, there are several hooks for the pre-defined actions which you can make use of. (Note that some hooks
have default implementations and you need to decide whether to call `super()` when overriding.)

### Step 2: Prepare neural network model

Just like what `controller/dml_app/nns/nn_fashion_mnist.py` does.

### Step 3: Prepare datasets and split them

just like what `controller/dml_tool/nn_fashion_mnist.py` does.

### Step 4: Prepare the controller and its runtime manager

A runtime manager (class `RuntimeManager`) is mainly responsible for managing the DML training process of all nodes.
It works similarly to a role, and you override `RuntimeManager.load_actions()` to add new actions. These actions may
listen to HTTP requests from the user (you) or Worker nodes, since the Flask app running on Controller is reachable by
both. Also, you can make use of the APIs provided by us to send data (messages) to the worker nodes.

The `Controller` class is mainly responsible for initializing test environments by reading an appConfig file. In many
cases you can just use the base class. But if you want to process the appConfig file in you own way, you can inherit
the class.

See `controller/controller_run_template.py` for example of `RuntimeManager` and `Controller`. It also contains a code
snippet to show how to initialize and run the controller.

### Step 5: Prepare the conf generator

A conf generator is used to generate conf files for the nodes, including all the information a node must be informed of
before and during the experiment (e.g. the part of dataset to use). There are two types of conf: dataset and structure
conf.

1. For _dataset_ conf, see `dml_tool/dataset_conf.py`. It should be enough for you.
2. For _structure_ conf, you may want to customize your own generator. See `dml_tool/structure_conf_template.py` for
instructions.

Both types of conf starts from reading an overall json file and convert it into separate json files for each of the
nodes.

## Run an experiment

After an experiment is constructed, you can run it with a specific configuration.

### Step 1: Define the test environment

You can use an `appConfig` YAML file to define your test environment, including network topology, tc links, etc. See `appConfig-template.py` for instructions (the template is not runnable).

After defining all the nodes involved in the experiment, you also need to generate conf files for them. Write the
overall conf json files and run the conf generators.

### Step 2: Run the workers and controller

1. You first start the Worker agent by running `worker/agent.py`.
2. Then go back to Controller and run the `Controller` (see the examples).
3. It takes a while to deploy the tc settings, so please set your DML to start running after receiving a certain
message, such as receiving a `GET` request for `/start`. When `tc finish` is displayed, start the experiment (e.g. by making a request to `/start` of the controller).

### Step 3: End the experiment

After the experiment is finished, results may be available. Make sure the Docker containers are stopped, and terminate
the Worker agents if needed. Then terminate the Controller. After that, you can run a new experiment with a different
configuration.