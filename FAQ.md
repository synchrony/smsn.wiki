# What is a "knowledge graph"?

It is a collection of Notes and connections between Notes. Notes can be about anything -- schedules, plans, feelings. Connections can be of whatever kind the user has words for: This is one of those, this requires that, do this by then, this could help me explain that to so-and-so ...

Each thing can have as many connections to anything else as reflects reality. Indeed, more.

Connections can be grouped into classes. This allows simplification -- just like using folders to separate many papers into fewer groups. (In fact, if papers could be in more than one place, then papers and folders would be equivalent to Semantic Synchrony.)

Connections are used to construct the view the user wants. If I want a list of everything that my baby requires that I cannot afford, it is in principle automatically discoverable, and already manually discoverable, assuming the data has been put in the graph. Other interesting lists are "Everything I every thought was interesting (about such-and-such)", "everything I don't understand about such-and-such" ...

Lists can overlap.

Writing into a knowledge graph is only slightly more difficult than writing something on paper. The key difference is that to put it in the knowledge graph, you have to connect it to something else. More things if you want, but definitely one thing. (Actually you can leave things disconnected, too, but then the computer can't help you navigate those. That system is equivalent to scraps of paper in a suitcase.)

Knowledge graph is an inclusive concept: Google and Siri use knowledge graphs. A mindmap (bubbles and arrows on paper) is a knowledge graph.

Graph databases can handle a lot of text fast. On a cheap 2014-era laptop, most views of a graph with more than 400,000 Notes are generated in less than ten miliseconds. 

The Semantic Synchrony data model is becoming more general. Initially the graph was a collection of plain text notes. Now git repositories can also be data sources. More generalizations (images? equations?) are forthcoming.

# What's the main use case?

Organizing, studying, writing, and planning. Collecting, quickly traversing, and selectively sharing notes. 

Trees generalize (flat) lists, and graphs generalize trees, so you could use a knowledge graph for anything you might use a list for. Semantic Synchrony integrates with google chrome, so surfing the graph and surfing the net are a unified experience. 

# Is it like a semantic wiki? git for structured data? distributed mindmap?

So far, users need not commit to any fixed ontology; they can invent categories as they see the need arise. It is no replacement for git, but it will let you construct and view treelike representations of the data's git history.