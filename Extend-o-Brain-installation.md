This page will show you how to build and install the back-end server (Java) and front-end UI (Emacs Lisp) components of Extend-o-Brain.  The code examples assume a Unix-like environment.

## Get Semantic Synchrony

Ah, the easy part:

```bash
git clone https://github.com/joshsh/smsn.git
cd smsn
```

To build SmSn, you will need a Java compiler (version 1.8) and [Apache Maven](http://maven.apache.org) (version 3.x).  To quickly build the entire project:

```
mvn clean install -DskipTests
```

## Install Rexster and SmSn Server

[Download](https://github.com/tinkerpop/rexster/wiki/Downloads) Rexster Server 2.6.0, unzip it, and move it to the location from which you would like to run it.  Now we need to configure Rexster and add SmSn Server to its classpath.  Copy the Extendo Server standalone JAR into Rexster's `ext` directory:

```bash
cp ~/projects/fortytwo/smsn/smsn-server/target/smsn-server-*-standalone.jar /usr/share/rexster/rexster-server-2.6.0/ext
```

Now modify the contents of [this file](https://github.com/joshsh/smsn/blob/master/doc/rexster-smsn-server-example.xml), replacing the `graph-name` value with the name you want Rexster to use for your knowledge base (I call mine "joshkb") and the `graph-location` value with the absolute path of a Neo4j directory which will be created for your data.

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

Brain-mode is the Emacs [major mode](https://www.gnu.org/software/emacs/manual/html_node/emacs/Major-Modes.html) which acts as a user interface to your graph of notes and properties, stored in Neo4j and made accessible by SmSn Server.  It is contained in the file [brain-mode.el](https://github.com/joshsh/smsn/blob/master/brain/src/main/lisp/brain-mode.el) and has a [directory](https://github.com/joshsh/smsn/tree/master/brain/src/main/lisp/required) of dependencies which must also be included.

One way to add these to your Emacs environment is to create a convenient directory under `~/.emacs.d`, and within this, create symbolic links to the libraries you need, including Brain-mode:

```
mkdir ~/.emacs.d/elisp
ln -s ~/projects/fortytwo/smsn/brain/src/main/lisp ~/.emacs.d/elisp/smsn-lisp
```

Now all you need is to add a few lines to your `~/.emacs` initialization file.  You can copy and modify the contents of [this example file](https://github.com/joshsh/smsn/blob/master/doc/brain-mode-init-example.el) or follow along below.

To add the library directory to the Emacs load-path and load Brain-mode:

```
(let ((default-directory "~/.emacs.d/elisp/"))
      (normal-top-level-add-subdirs-to-load-path))

(require 'brain-mode)
```

Also in your initialization file, you will need to configure Brain-mode to match your Rexster configuration:

```
(defvar smsn-rexster-url "http://localhost:8182")
(defvar smsn-rexster-graph "joshkb")
```

If you will synchronize your knowledge base with a GraphML file (for example, in a version-controlled directory), add a default location for the file:

```
(defvar smsn-default-graphml-file "/Volumes/encrypted/personal-git-repo/joshkb.xml")
```

Additional file-related variables -- for export only -- include `smsn-default-vertices-file` (for all notes in a tab-separated format), `smsn-default-edges-file` (for an adjacency list of parent-child relationships), `smsn-default-rdf-file` (for a full RDF inference dump), and `smsn-default-webrdf-file` (for a Web of Data -safe RDF inference dump of all public information).

Provided that Rexster is running, you should be able to use Brain-mode key bindings, all of which begin with `C-c`, to interact with your knowledge base as soon as you start Emacs and type

```
M-x brain-mode
```