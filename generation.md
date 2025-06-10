
# Why modularized generation?

- reuse components for more than one profile
- division of labor on expert topics
- doing the RSE curriculum RSE-style (open source, collaboratively...)
- allows for automated input in future

# Reference Example: Programming module

## A general module that teaches programming for RSE

- contains a general description and optional partial description files
- consist of several planned lectures
- contains a set of competences that can be acquired
- contains a set of educational sources
  - mappings to existing modules
  - mappings to existing reference standards
  - mapping to existing programs

Example module/component here: [https://github.com/the-teachingRSE-project/RSE-Masters/tree/main/components/gen_programming](https://github.com/the-teachingRSE-project/RSE-Masters/tree/main/components/gen_programming)

The idea of generation is to be flexible in producing different output files for each module. It also allows for constraint solving of different requirements. Finally, it allows the generation of modules based on existing curriculums. 

In order to run:

## How To Run

- cd generation # go in generation dir
- install python requirements from requirement.txt
- python generate_all.py # run the templating logic
- cd .. # go back in root dir
- Windows PS:
  - quarto render --profile doc; quarto preview --profile website
- Linux/ Windows CMD:
  - quarto render --profile doc && quarto preview --profile website
 






