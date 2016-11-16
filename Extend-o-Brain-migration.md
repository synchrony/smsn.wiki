This page will explain how to migrate your knowledge base from Extend-o-Brain 1.1 to Extend-o-Brain 1.2.

### Step 1: export your PKB to GraphML

Use the shortcut "C-c C-w g" to export your knowledge base.  Make sure you see a red prompt, indicating that all of your data (including private data) will be included in the exported graph.

### Step 2: start the Gremlin Console and install the Neo4j plugin

Download [Gremlin Console](https://tinkerpop.apache.org/) and execute `bin/gremlin.sh`.  Then in the Console, type:

```groovy
:install org.apache.tinkerpop neo4j-gremlin 3.2.3
:q
```

Now restart Gremlin Console with `bin/gremlin.sh`.

### Step 3: transform your PKB in Gremlin Console

We just need to add an "__id" property for each element.  Change the file names below as needed.

```groovy
graph = TinkerGraph.open()
graph.io(IoCore.graphml()).readGraph("/tmp/joesbrain.xml")
for (v in graph.traversal().V()) v.property("__id", v.id())
graph.io(IoCore.graphml()).writeGraph("/tmp/joesbrain-with-ids.xml")
```

### Step 4: load the transformed PKB into Neo4j

Using a directory that does not yet exist, execute:

```groovy
:plugin use tinkerpop.neo4j
graph = Neo4jGraph.open('/tmp/neo4j')
g = graph.traversal()
graph.io(IoCore.graphml()).readGraph("/tmp/joesbrain-with-ids.xml");
```

The directory `/tmp/neo4j` now contains your knowledge base.  Move it to a permanent location and point Gremlin Server to it, as described in [[Extend-o-Brain installation]].