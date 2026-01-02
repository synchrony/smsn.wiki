# Legacy TinkerPop/Neo4j Backend

Prior to version 2.0, Semantic Synchrony used [Apache TinkerPop](https://tinkerpop.apache.org/) with a [Neo4j](https://neo4j.com/) backend for graph storage. The server ran as a plugin to Gremlin Server.

This approach has been replaced with a standalone file-based server using SQLite and Lucene for indexing, with notes stored as plain text `.smsn` files that can be version-controlled with Git.

## Archived Documentation

The following pages document the legacy TinkerPop-based system:

- [Gremlin-on-the-Graph](Gremlin-on-the-Graph.md) - Querying the graph with Gremlin Console
- [Upgrading](Upgrading.md) - Migration from TinkerPop v2 to v3
- [Running-Semantic-Synchrony-and-Emacs-in-a-single-Docker-container](Running-Semantic-Synchrony-and-Emacs-in-a-single-Docker-container.md) - Legacy Docker setup

## Current Installation

See the [Installation](../Installation.md) guide for current setup instructions.
