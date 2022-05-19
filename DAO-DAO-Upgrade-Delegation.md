In order to quickly perform security upgrades a DAO may want to
delegate module upgrade authority to a smaller subDAO. Allowing that
subDAO to unilaterally perform upgrades comes with risks. The subDAO
may swap in a malicious module that allows them to take over the DAO.

To mitigate this risk, I propose a proposal module with the following
properties:

1. Only one "admin" (read: subDAO) may create proposals.
2. When a proposal is created the module pauses the core module for
   the duration of that proposal.
3. (maybe) When proposals are created the admin may select an
   arbitrary block height from which voting power queries are
   performed.

Imagine the following scenario: a vulnerability in a DAO DAO module is
discovered. It either may not be immediately exploitable or may not be
publicly known. A possible mitigation is known. The subDAO delegated
upgrade authority may then:

1. Create a proposal to swap out the offending module, pausing the
   core module in the process.
2. DAO members validate the proposal and then vote on its outcome.
3. Should the proposal be passed members take care to execute it in
   the same block as the DAO unpauses.

Excluding the possibility of a future proposal module that allows the
creation of execution of a proposal in one block, there will be no
window in which a malicious proposal module could execute a message on
the DAO.

Should we choose feature (3) above a DAO will also be able to recover
from a state in which voting power has been manipulated but the issue
has been caught before that manipulation has allowed for a message to
be executed on the core module.
