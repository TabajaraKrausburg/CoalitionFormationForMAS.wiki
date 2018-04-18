## Approaches
We experimented three approaches considering a set of three jobs:
- Coalition Formation using C-Link algorithm
- Coalition Formation using DC algorithm
- Task allocation approach based on Contract Net Protocol

## Configuring Branches
The experiments were executed using git, we create one branch of the code for each approach. From the code in the master branch, the modifications to create the branches are the following:
- Task Allocation approach
  - In file: CoalitionFormationForMAS/DissertationProject/src/agt/strategies/initiator.asl
    - make sure line 115 is uncommented
    - make sure line 116 is commented
    - make sure line 192 is uncommented
    - make sure line 193 is commented
- C-Link algorithm
  - In file: CoalitionFormationForMAS/DissertationProject/src/agt/strategies/initiator.asl
    - make sure line 115 is commented
    - make sure line 116 is uncommented
    - make sure line 192 is commented
    - make sure line 193 is uncommented
  - In file: CoalitionFormationForMAS/DissertationProject/src/agt/strategies/coalition/coalition.asl
    - make sure line 65 is commented
    - make sure line 66 is uncommented
  - In file: CoalitionFormationForMAS/DissertationProject/src/env/env/CFArtefact.java
    - make sure line 322 is uncommented
    - make sure line 323 is commented
- DC algorithm
  - In file: CoalitionFormationForMAS/DissertationProject/src/agt/strategies/initiator.asl
    - make sure line 115 is commented
    - make sure line 116 is uncommented
    - make sure line 192 is commented
    - make sure line 193 is uncommented
  - In file:  CoalitionFormationForMAS/DissertationProject/src/agt/strategies/coalition/coalition.asl
    - make sure line 65 is uncommented
    - make sure line 66 is commented
  - In file: CoalitionFormationForMAS/DissertationProject/src/env/env/CFArtefact.java
    - make sure line 322 is commented
    - make sure line 323 is uncommented

 ## Running Experiments
In order to execute the codes you must run script:  CoalitionFormationForMAS/DissertationProject/experiment/expiriment.sh

Into this script you configure what are the **destination folder**, **branches**, **experiments**, and **number of simulations** you want to perform.