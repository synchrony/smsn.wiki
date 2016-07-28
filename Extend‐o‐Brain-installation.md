This page will show you how to build and install the back-end server (Java) and front-end UI (Emacs Lisp) components of Extend-o-Brain.  The code examples assume a Unix-like environment.

## Get Semantic Synchrony

Ah, the easy part:

```bash
git clone https://github.com/joshsh/smsn.git
cd smsn
```

To build SmSn, you will need a Java compiler (version 1.8) and [Apache Maven](http://maven.apache.org) (version 3.x).  To build the entire project:

```
mvn clean install
```

## Install Rexster and SmSn Server

[Download](https://github.com/tinkerpop/rexster/wiki/Downloads) Rexster Server 2.6.0, unzip it, and move it to the location from which you would like to run it.  Depending on your environment, you may need to build Rexster [from source](https://github.com/tinkerpop/rexster).  Now we need to configure Rexster and add SmSn Server to its classpath.  Copy the SmSn Server standalone JAR into Rexster's `ext` directory:

```bash
cp ~/projects/smsn/smsn-server/target/smsn-server-*-standalone.jar /usr/share/rexster/rexster-server-2.6.0/ext
```

Now modify the contents of [this file](https://github.com/joshsh/smsn/blob/master/doc/rexster-smsn-server-example.xml), replacing the `graph-name` value with the short name you want Rexster to use for your knowledge base and the `graph-location` value with the absolute path of a Neo4j directory which will be created for your data.

Assuming you have named the file `smsn-rexster.xml` and placed it in Rexster's directory, you can start Rexster with:

```bash
bin/rexster.sh -s -c smsn-rexster.xml
```

It is best to start Rexster, which should now be running and serving the graph you have configured, in a screen session or as a background process.  You should see some output like this:

```
[INFO] HttpRexsterServer - Rexster Server running on: [http://localhost:8182]
[INFO] RexProRexsterServer - RexPro Server bound to [0.0.0.0:8184]
[INFO] ShutdownManager$ShutdownSocketListener - Bound shutdown socket to /127.0.0.1:8183. Starting listener thread for shutdown requests.
```

## Install Emacs

Emacs 23 or higher is required for use with Extend-o-Brain.  [Download](http://www.gnu.org/software/emacs/#Obtaining) and install the appropriate distribution for your environment.

## Install Brain-mode

Brain-mode is the Emacs [major mode](https://www.gnu.org/software/emacs/manual/html_node/emacs/Major-Modes.html) which acts as a user interface to your graph of notes and properties, stored in Neo4j and made accessible by SmSn Server.  It can be found in its own GitHub repository [here](https://github.com/joshsh/brain-mode) and downloaded with

```bash
git clone https://github.com/joshsh/brain-mode.git
```

One way to add Brain-mode and its dependencies to your Emacs environment is to create a directory under `~/.emacs.d`, and within this, create a symbolic link to Brain-mode:

```
mkdir ~/.emacs.d/elisp
ln -s ~/projects/brain-mode ~/.emacs.d/elisp/brain-mode
```

Now all you need is to add a few lines to your `~/.emacs` initialization file.  You can copy and modify the contents of [this example file](https://github.com/joshsh/brain-mode/blob/master/doc/brain-mode-init-example.el) or follow along below.

To add the library directory to the Emacs load-path and load Brain-mode:

```
(let ((default-directory "~/.emacs.d/elisp/"))
      (normal-top-level-add-subdirs-to-load-path))

(require 'brain-mode)
```

Also in your initialization file, you will need to configure Brain-mode to match your Rexster configuration:

```
(defvar brain-rexster-url "http://localhost:8182")
(defvar brain-rexster-graph "joshkb")
```

If you will synchronize your knowledge base with a GraphML file (for example, in a version-controlled directory), add a default location for the file:

```
(defvar brain-default-graphml-file "/Volumes/encrypted/personal-git-repo/joshkb.xml")
```

Additional file-related variables -- for export only -- include `brain-default-vertices-file` (for all notes in a tab-separated format), `brain-default-edges-file` (for an adjacency list of parent-child relationships), `brain-default-rdf-file` (for a full RDF inference dump), and `brain-default-webrdf-file` (for a Web of Data -safe RDF inference dump of all public information).

Provided that Rexster is running, you should be able to use Brain-mode key bindings, all of which begin with `C-c`, to interact with your knowledge base as soon as you start Emacs and type

```
M-x brain-mode
```