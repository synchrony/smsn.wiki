This page will show you how to build and install the back-end server (Java) and front-end UI (Emacs Lisp) components of Extend-o-Brain.  The code examples assume a Unix-like environment.

## Get Extendo

## Install Rexster and Extendo Server

## Install Emacs

Emacs 23 or higher is required for use with Extend-o-Brain.  [Download](http://www.gnu.org/software/emacs/#Obtaining) and install the appropriate distribution for your environment.

## Install Brain-mode

Brain-mode is the Emacs Lisp library which acts as a user interface to your graph of notes and properties, stored in Neo4j and made accessible by Extendo Server.  It is contained in the file [brain-mode.el](https://github.com/joshsh/extendo/blob/master/extendo-brain/src/main/lisp/brain-mode.el) and has a [directory](https://github.com/joshsh/extendo/tree/master/extendo-brain/src/main/lisp/required) of dependencies which must also be included.

One ways to add these to your Emacs environment is to create a convenient directory under `~/.emacs.d` and with a symbolic link to the libraries you need, including Brain-mode:

```
mkdir ~/.emacs.d/elisp
ln -s ~/projects/fortytwo/extendo/extendo-brain/src/main/lisp ~/.emacs.d/elisp/extendo
```

Then in your `~/.emacs` initialization file:

```
(let ((default-directory "~/.emacs.d/elisp/"))
      (normal-top-level-add-subdirs-to-load-path))
```

Also in your initialization file, you will need to configure Brain-mode for your environment, including telling Brain-mode where Rexster is and what your graph is called.  I call my knowledge base "joshkb", which is the name Rexster assigns to the graph.

```
(defvar exo-rexster-url "http://localhost:8182")
(defvar exo-rexster-graph "joshkb")
```

If you will synchronize your knowledge base with a GraphML file (for example, in a version-controlled directory), add a default location for the file:

```
(defvar exo-default-graphml-file "/encrypted-volume/versioned-directory/joshkb.xml")
```

Additional file-related variables -- for export only -- include `exo-default-vertices-file` (for all notes in a tab-separated format), `exo-default-edges-file` (for an adjacency list of parent-child relationships), `exo-default-rdf-file` (for a full RDF inference dump), and `exo-default-webrdf-file` (for a Web of Data -safe RDF inference dump of all public information).

Last but not least, don't forget to load Brain-mode with `require`:

```
(require 'brain-mode)
```

Provided that Rexster is up and running, and serving the graph you specified, you should be able to use Brain-mode key bindings, all of which begin with `C-c`, to interact with your knowledge base as soon as you start Emacs.
