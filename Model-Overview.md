# The Model

A model in clams is a single unit of deployment. It is the root object containing all necessary information
about an architecture and all its parameters. 

In this page, we introduce all objects that are part of the model and how they relate to each other.

## High-Level Overview

A model contains in essence two lists. A list which stores all graphs, and a list which stores all
components that are used in the graphs. A graph has nodes and edges. However, we have two different graph types:
sequence graphs, and user profiles. In sequence graphs, the nodes can be shared across multiple graphs. This nodes are the component in the list of the model. The nodes in the user profile refer to sequence graphs.    