#### Warning: The master and develop branches use different names for smsn-mode
For both smsn and smsn-mode, there are two branches: "master" and "develop". Master is stable, develop is newer. If you use the master branch of smsn, you'll need to use the master branch of smsn-mode, and vice-versa. If you use the develop branch of smsn, you'll need to use the develop branch of smsn-mode, and vice-versa.

The latest master branch of smsn-mode dates back to a time when it was called brain-mode, not smsn-mode. These instructions are otherwise accurate, but to start smsn-mode (if you're using the master branch) you'll have to type `M-x brain-mode` instead of `M-x smsn-mode`.

# Installing Semantic Synchrony

This page will show you how to build and install Semantic Synchrony's front-end UI (Emacs in smsn-mode) and, if necessary, its back-end server (smsn).

There are three ways to install:

* The easiest way: Use the online graph. This way you don't have to run the server. Just install Emacs, then install smsn-mode for Emacs, then use the shared graph hosted at fortytwo.net. (You can download ("export") a copy of the data if you want.) To install this way, skip to step 6 (Install Emacs). Note that the online graph uses the master branch of smsn, so you'll need to use the master branch of smsn-mode to access it.
* The next easiest way: First, [run SmSn in a Docker container](https://hub.docker.com/r/jeffreybbrown/smsn/). Then skip on this page to Step 5.1 (Test Gremlin Server), and work your way down.
* The hard way: Install SmSn natively. Follow this page from the beginning.

There is no disadvantage to running in a Docker container versus running natively.

The code examples assume a Unix-like environment (including Linux and Mac OS). If you use Windows, the first and second installation methods should work fine, but they are untested; let us know how it goes!

## Step 1: get Semantic Synchrony

Ah, the easy part:

```bash
git clone https://github.com/synchrony/smsn.git
cd smsn
```

To build SmSn, you will need a Java compiler (version 1.8) and Apache Maven (version 3.x). To build the entire project:

```bash
mvn clean install
```

## Step 2: install Gremlin Server

Download [Gremlin Server](https://www.apache.org/dyn/closer.lua/tinkerpop/3.2.4/apache-tinkerpop-gremlin-server-3.2.4-bin.zip), unzip it, and move it to the location from which you would like to run it.

## Step 3: install the Neo4j and SmSn plugins in Gremlin Server

For [Neo4j](https://neo4j.com/) support, cd into Gremlin Server's directory and execute:

```bash
bin/gremlin-server.sh -i org.apache.tinkerpop neo4j-gremlin 3.2.4
```

If you encounter any issues during this process, be sure to read the TinkerPop documentation on [Grape configuration for Gremlin](http://tinkerpop.apache.org/docs/current/reference/#gremlin-applications).

For SmSn support, you must create a smsn directory under gremlin-server/ext and copy the SmSn Server standalone JAR into it:

```bash
mkdir -p ext/smsn/plugin
cp $SMSN_DIR/smsn-server/target/smsn-server-*-standalone.jar ext/smsn/plugin
```

...where `SMSN_DIR` is the SmSn source directory. This assumes that you have already built SmSn as in Step #1.

## Step 4: configure Gremlin Server for use with SmSn

Now we need to tell Gremlin Server about your graph and how you want to access it. There will be one configuration file for the graph, and another for the plugin.

Modify the file [neo4j-example.properties](https://github.com/synchrony/smsn/blob/master/smsn-server/doc/neo4j-example.properties) and put it in Gremlin Server's conf directory, replacing the value of `gremlin.neo4j.directory` with the file system location of your graph. If this directory does not already exist, it will be created.

Next, modify the file [smsn-example.properties](https://github.com/synchrony/smsn/blob/master/smsn-server/doc/smsn-example.properties) and put it in Gremlin Server's `conf` directory, replacing the value of `net.fortytwo.smsn.activityLog`; this is a flat file to which a stream of view and edit operations will be recorded. Configuration properties for other SmSn features can also be set here.

Finally, modify the file [gremlin-server-smsn-example.yaml](https://github.com/synchrony/smsn/blob/master/smsn-server/doc/gremlin-server-smsn-example.yaml) and put it in Gremlin Server's `conf` directory, replacing the `graphs/graph` and `scriptEngines/smsn/scripts` values with the names of the two files created above, if different.

## Step 5: start Gremlin Server

Assuming you have placed `gremlin-server-smsn-example.yaml` in Gremlin Server's conf directory, you can start the server (while giving it some extra heap space) with:

```bash
export JAVA_OPTIONS="-Xmx500M"
bin/gremlin-server.sh conf/gremlin-server-smsn-example.yaml
```

It is best to start Gremlin Server, which should now be running and serving the graph you have configured, in a screen session or as a background process. You should see some output like this:

```bash
[INFO] GremlinServer - 
         \,,,/
         (o o)
-----oOOo-(3)-oOOo-----

[INFO] GremlinServer - Configuring Gremlin Server from conf/gremlin-server-smsn.yaml
[...]
[INFO] GraphManager - Graph [graph] was successfully configured via [conf/neo4j-joesgraph.properties].
[INFO] ServerGremlinExecutor - Initialized Gremlin thread pool.  Threads in pool named with pattern gremlin-*
[...]
[INFO] ServerGremlinExecutor - A GraphTraversalSource is now bound to [g] with graphtraversalsource[neo4jgraph[Community [/tmp/neo4j]], standard]
[...]
[INFO] GremlinServer$1 - Channel started at port 8182.
```

### Step 5.1: test Gremlin Server

If using HTTP, you can test that Gremlin Server is running with:

```bash
host=localhost
port=8182
curl http://$host:$port/gremlin
```

If using WebSocket (note that this will soon become the default), use:

```bash
host=localhost
port=8182
curl -i -N -vv -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Host: $host" -H "Origin: http://$host" -k "http://$host:$port/gremlin"
```

## Step 6: install Emacs

[Emacs 23](https://www.gnu.org/software/emacs/) or higher is required for use with Semantic Synchrony. Download and install the appropriate distribution for your environment.

## Step 7: install SmSn-mode for Emacs

[SmSn-mode](https://github.com/synchrony/smsn-mode) is the Emacs major mode which acts as a user interface to your graph of notes and properties, stored in Neo4j and made accessible by Gremlin Server and the SmSn script engine. It can be found in its own GitHub repository here and downloaded with

```bash
git clone https://github.com/synchrony/smsn-mode.git
```

One way to add SmSn-mode and its dependencies to your Emacs environment is to create a directory under ~/.emacs.d, and within this, create a symbolic link to SmSn-mode:

```bash
mkdir ~/.emacs.d/elisp
ln -s WHERE/IT/IS/smsn-mode/lisp ~/.emacs.d/elisp/smsn-mode-lisp
```

(Rather than WHERE/IT/IS, substitute the path to the smsn-mode folder you created when you ran `git clone`.)

Now all you need is to add a few lines to your `~/.emacs` initialization file. You can copy and modify the contents of the example .el file [here](https://github.com/synchrony/smsn-mode/blob/master/doc) or follow along below.

To add the library directory to the Emacs load-path and load SmSn-mode:

```Lisp
(let ((default-directory "~/.emacs.d/elisp/"))
      (normal-top-level-add-subdirs-to-load-path))

(require 'smsn-mode)
```

### To use the shared graph at fortytwo.net

This way you don't have to have smsn (the back end server) installed at all. Just add the following line to your .emacs file:
```Lisp
(defvar smsn-server-host "fortytwo.net")
```

### Optional tweaks | Troubleshooting

If Gremlin Server is not accessible at the default `127.0.0.1:8182`, or does not use the default HTTP protocol, override the `smsn-server-host`, `smsn-server-port`, and/or `smsn-server-protocol` variables:

```Lisp
(defvar smsn-server-protocol "websocket")  ;; use "http" or "websocket"
(defvar smsn-server-host "example.org")
(defvar smsn-server-port 8182)
```

If you plan to keep your knowledge base in sync with a [GraphML](http://graphml.graphdrawing.org/) file, add a default location for the file:

```Lisp
(defvar smsn-default-graphml-file "/data/my-graph.xml")
```

Additional file-related variables -- for export only -- include `smsn-default-vertices-file` (for all notes in a tab-separated format), `smsn-default-edges-file` (for an adjacency list of parent-child relationships), and others for advanced or experimental features.

## Step 8: profit!

Provided that Gremlin Server is running, you should be able to use SmSn-mode key bindings, all of which begin with `C-c`, to interact with your knowledge graph as soon as you start Emacs and type:

```
M-x smsn
```

To start, you can either create a root atom with `C-c n` or import an existing graph from GraphML with `C-c C-r g`. 

This brief [howto](https://github.com/synchrony/smsn/wiki/What-you-need-to-know-to-use-Semantic-Synchrony) explains everything you will need to know to use Semantic Synchrony. It assumes no prior familiarity with Emacs, knowledge graphs, or any other technology. (For a brief list of critical commands, or the complete list, see the [smsn-mode wiki](https://github.com/synchrony/smsn-mode/wiki).