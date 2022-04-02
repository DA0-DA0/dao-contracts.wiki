Our v1 DAO DAO contracts are nearly done and scheduled to complete
their audit soon. The spec for those contracts is [outlined
here](https://github.com/DA0-DA0/dao-contracts/wiki/DAO-DAO-v1-Contracts-Design).

Here's what I'm thinking about for a roadmap for once those contracts
are put together:

1. Get the current frontend up to spec with the designs so we have a
   good basis to work on. WIP
   [here](https://github.com/DA0-DA0/dao-ui/pull/457).
2. Combine the DAO and Multisig pages under the umbrella of
   "orgainzation" and update the frontend to support v1 contracts.
3. Deploy (1) and (2) and start finding bugs.
4. Updating the creation flow to follow the one outlined
   [here](https://www.figma.com/file/LJAefWlIUiboWcafOBFNxe/DAO-DAO-Playground?node-id=295%3A46).
   Complete designs for this are currently WIP.
5. Create a DAO DAO tutorial that appears when no proposals have been
   created which walks the DAO creator through a proposal to customize
   their DAO's display.

Here's what that looks like in diagram form:

```
  +----------------------+               +---------------------+
  |                      |               |                     |
  | v1 contracts         |               | sync frontend w/    |
  |                      |               | designs             |
  |                      |               |                     |
  +-----------+----------+               +---------------------+
              +------                      ---/
                     \----+             |-/
                          v             v
                        +------------------+
                        |                  |
                        | v1 contract      |
                    ----| frontend support |---
                +--/    |                  |   \---
                |       +------------------+       \+
                |                                   |
                |                                   |
        +-------v--------+                  +-------v----------+
        |                |                  |                  |
        | creation       |                  | DAO page         |
        | wizard         |                  | customization    |
        |                |                  |                  |
        +----------------+                  +------------------+
             \                                          /
              \                                        /
               \          +----------------+          /
                \-------> |                |<---------
                          | DAO tutorial   |
                          |                |
                          |                |
                          +----------------+
```
