This page will show you how to build and install the back-end server (Java) and front-end UI (Emacs Lisp) components of Extend-o-Brain.  The code examples assume a Unix-like environment.

There's a shortcut! If you run [SmSn in a Docker container](https://hub.docker.com/r/jeffreybbrown/smsn.2017-03-12.0/), then after doing that you can skip on this page to step 6: installing Emacs.

## Step 1: get Semantic Synchrony

Ah, the easy part:

```bash
git clone https://github.com/joshsh/smsn.git
cd smsn
```

To build SmSn, you will need a Java compiler (version 1.8) and [Apache Maven](http://maven.apache.org) (version 3.x).  To build the entire project:

```
mvn clean install
```

## Step 2: install Gremlin Server

Download [Gremlin Server](https://www.apache.org/dyn/closer.lua/tinkerpop/3.2.4/apache-tinkerpop-gremlin-console-3.2.4-bin.zip), unzip it, and move it to the location from which you would like to run it.

## Step 3: install the Neo4j and SmSn plugins in Gremlin Server

For Neo4j support, cd into Gremlin Server's directory and execute:

```bash
bin/gremlin-server.sh -i org.apache.tinkerpop neo4j-gremlin 3.2.4
```

If you encounter any issues during this process, be sure to read the TinkerPop [documentation](http://tinkerpop.apache.org/docs/current/reference/#gremlin-applications) on Grape configuration for Gremlin.

For SmSn support, you must create a smsn directory under gremlin-server/ext and copy the SmSn Server standalone JAR into it:

```bash
mkdir -p ext/smsn/plugin
cp $SMSN_DIR/smsn-server/target/smsn-server-*-standalone.jar ext/smsn/plugin
```

...where `SMSN_DIR` is the SmSn source directory. This assumes that you have already built SmSn as in Step #1.


## Step 4: configure Gremlin Server for use with SmSn

Now we need to tell Gremlin Server about your graph and how you want to access it.  There will be one configuration file for the graph, and another for the plugin.

Modify the file [neo4j-example.properties](https://raw.githubusercontent.com/joshsh/smsn/develop/smsn-server/doc/neo4j-example.properties) and put it in Gremlin Server's `conf` directory, replacing the value of `gremlin.neo4j.directory` with the file system location of your graph.  If this directory does not already exist, it will be created.

Next, modify the file [smsn-example.properties](https://raw.githubusercontent.com/joshsh/smsn/develop/smsn-server/doc/smsn-example.properties) and put it in Gremlin Server's `conf` directory, replacing the value of `net.fortytwo.smsn.activityLog`; this is a flat file to which a stream of view and edit operations will be recorded.  Configuration properties for other SmSn features can also be set here.

Finally, modify the file [gremlin-server-smsn-example.yaml](https://raw.githubusercontent.com/joshsh/smsn/develop/smsn-server/doc/gremlin-server-smsn-example.yaml) and put it in Gremlin Server's `conf` directory, replacing the `graphs/graph` and `scriptEngines/smsn/scripts` values with the names of the two files created above, if different.


## Step 5: start Gremlin Server

Assuming you have placed `gremlin-server-smsn-example.yaml` in Gremlin Server's `conf` directory, you can start the server (while giving it some extra heap space) with:

```bash
export JAVA_OPTIONS="-Xmx500M"
bin/gremlin-server.sh conf/gremlin-server-smsn-example.yaml
```

It is best to start Gremlin Server, which should now be running and serving the graph you have configured, in a screen session or as a background process.  You should see some output like this:

```
[INFO] GremlinServer - 
         \,,,/
         (o o)
-----oOOo-(3)-oOOo-----

[INFO] GremlinServer - Configuring Gremlin Server from conf/gremlin-server-smsn.yaml
[...]
[INFO] GraphManager - Graph [graph] was successfully configured via [conf/neo4j-joesbrain.properties].
[INFO] ServerGremlinExecutor - Initialized Gremlin thread pool.  Threads in pool named with pattern gremlin-*
[...]
[INFO] ServerGremlinExecutor - A GraphTraversalSource is now bound to [g] with graphtraversalsource[neo4jgraph[Community [/tmp/neo4j]], standard]
[...]
[INFO] GremlinServer$1 - Channel started at port 8182.
```

## Step 6: install Emacs

Emacs 23 or higher is required for use with Extend-o-Brain.  [Download](http://www.gnu.org/software/emacs/#Obtaining) and install the appropriate distribution for your environment.

## Step 7: install Brain-mode for Emacs

Brain-mode is the Emacs [major mode](https://www.gnu.org/software/emacs/manual/html_node/emacs/Major-Modes.html) which acts as a user interface to your graph of notes and properties, stored in Neo4j and made accessible by Gremlin Server and the SmSn script engine.  It can be found in its own GitHub repository [here](https://github.com/joshsh/brain-mode) and downloaded with

```bash
git clone https://github.com/joshsh/brain-mode.git
```

One way to add Brain-mode and its dependencies to your Emacs environment is to create a directory under `~/.emacs.d`, and within this, create a symbolic link to Brain-mode:

```
mkdir ~/.emacs.d/elisp
ln -s ~/projects/brain-mode/lisp ~/.emacs.d/elisp/brain-mode-lisp
```

Now all you need is to add a few lines to your `~/.emacs` initialization file.  You can copy and modify the contents of [this example file](https://github.com/joshsh/brain-mode/blob/develop/doc/brain-mode-init-example.el) or follow along below.

To add the library directory to the Emacs load-path and load Brain-mode:

```
(let ((default-directory "~/.emacs.d/elisp/"))
      (normal-top-level-add-subdirs-to-load-path))

(require 'brain-mode)
```

If Gremlin Server is not accessible at the default `http://127.0.0.1:8182`, override the `brain-server-url` variable:

```
(defvar brain-server-url "http://example.org/brain:8182")
```

If you plan to keep your knowledge base in sync with a GraphML file, add a default location for the file:

```
(defvar brain-default-graphml-file "/Volumes/encrypted/my_stuff/brain.xml")
```

Additional file-related variables -- for export only -- include `brain-default-vertices-file` (for all notes in a tab-separated format), `brain-default-edges-file` (for an adjacency list of parent-child relationships), and others for advanced or experimental features.

## Step 8: profit!

Provided that Gremlin Server is running, you should be able to use Brain-mode key bindings, all of which begin with `C-c`, to interact with your knowledge base as soon as you start Emacs and type

```
M-x brain-mode
```

To start, you can either create a root atom with `C-c n` or import an existing graph from GraphML with `C-c C-r g`.  See [Brain-mode command reference](https://github.com/joshsh/brain-mode/wiki/Brain-mode-command-reference).