# JUnitXML module

## Summary

This JUnitXML module was created by AI, using the Qwen coder.

## Creating the C module

The input was largely just a text file I wrote 4 years ago for a module that I thought might be helpful in providing test output reports. I have given guidance to the AI where it was going wrong - like it didn't understand RISC OS filename conventions, or did not know how to invoke tools.

There were some mistakes in my guidance, like the CLAUDE.md file contains contradictory statements, but largely it managed to cope.

A [full transcript](AI-transcript) of the initial session is available.

## Generating the PyModule

The PyModule was created using a prompt:

> This repository contains a C implementation of a RISC OS module to create JUnit XML files (the directories C, H, the `Makefile,fe1` file and the VersionNum file). The API is defined in JUnitXML.md

> It also contains a copy of RISC OS Pyromaniac in the `pyromaniac` directory. You may not change the `pyromaniac` directory. The PYROMANIAC.md file contains initial information about how to work with RISC OS Pyromaniac.

> I would like you to create a new RISC OS Pyromaniac module called `junitxml.py` which implements the same interface as the C module.
The Example,fd1 file is a BBC BASIC test which checks whether the C module is working. This test should pass for the RISC OS Pyromaniac module as well.
The Pyromaniac code within the `pyromaniac` directory in `riscos/pymods/core/fileswitchcommands.py` contains examples of access to files, strings and memory.
The file `riscos/pymods/core/taskwindow.py` contains examples of the implementation of SWI calls.


This took a lot of iteration as there were many problems both with my skill for PyModules and the tooling that allowed the AI to test its work being broken. However, the results have produced much better guidance for the future.

## Generating the PRM-in-XML documentation

The documentation was created using a prompt:

> Create PRM-in-XML documentation for the module interface.

And then we iterated a few times on things that were wrong, with it showing me the results each time.
