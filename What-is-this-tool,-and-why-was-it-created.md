The Light Dark Matter eXperiment (LDMX) is a small-scale missing momentum dark matter detector that is currently in its planning/viability study stage. Despite its small scale, LDMX requires a substantial amount of digital resources for simulation and data storage. However, due to resource limitations, designing and maintaining such infrastructure is a challenge.

To address this challenge, the Lightweight Distributed Computing System (LDCS) was created to provide the necessary digital infrastructure for LDMX. The system is distributed among a number of computational servers and storage centers and requires a cataloging system to keep track of where each file is stored. This is where the Rucio system comes in. However, sometimes there are mismatches between the Rucio catalog and the actual storage, leading to dark data - data that exists in storage but is not used for any productive goal.

During my bachelor's degree, I developed the Dark Data Search (DDS) toolkit to find and categorize different types of dark data. While the tools work for their purpose, they are not production-ready. Therefore, DDS version II was created to address the limitations of the original version and make it ready for long-term use in the LDMX/LDCS collaboration.

![20731847](https://github.com/PiotrYartsev/project/assets/55767612/ea0d5723-4496-47ee-9607-5c98ecd50611)
