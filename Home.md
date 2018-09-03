# What is CityIO?

# A cultural bridge
![](https://rgnn.org/wp-content/uploads/2018/08/culture-gap-750x500.jpg)
- communication protocol to have several clients work together
  - specifing what kind of data format most suits for all (with a hint of politics)

- (lower case)architecture to enforce collaboration within network

- server program (FYI, written in [Go lang](https://golang.org))
  - saves tables to have different software (visualization, simulation) read/write information
  - exposes a REST API (=url's) to serve json files, representiving table info
  - yes, its centralized


# future plans (2018 fall present)
- caching, hashing
  - Number of simulation solvers (*GAMA, Ai, ChoiceModels) are growing. (2018 trend of cityscope project?)
    - It is functionally useful to have methods to cache and archive table states, to reduce redundant computation.
    - It is, research wise, interesting to save the state of tables and being able to compare different proposals.
- ergonimics on endpoints
  - currently very crude endpoint design, can be improved using sophisticated queries (w/ backward compat)
- decentralize

# Resources

- [API](https://github.com/mitmedialab/cityioserver/wiki/API)

    shows the endpoint URLs for clients to operate various request through HTTP. (ex. Getting a table data, Updating table data... etc.)

- [Client Examples](https://github.com/mitmedialab/cityioserver/wiki/Client-Examples)

    shows hello world examples from each client in different frameworks (GAMA, Grasshopper, Unity ... etc)

- [Data Mapping of Id and types](https://github.com/mitmedialab/cityioserver/wiki/Data-Mapping-of-Id-and-types)

    shows the mapping between id and types

- [Running it Locally](https://github.com/mitmedialab/cityioserver/wiki/Running-it-locally)

    shows how to run a local instance of this script
