## Introduction
What is a component? In order to understand what a component is, DISCO's processing has to be explained - more concisely, the creation part.

# Overview
DISCO's output is in every case a string, it doesn't matter whether this string is programming code, a book's chapters, or a Heat template. This string is usually composed of several different parts that are concatenated to a very long string. DISCO then takes this string and submits it to the deploy method of a class Deployer or one of its subclasses.

# Components
The question now is: where does DISCO get these substrings from, that are inserted into the long string? This is the part where the components come into play. A component is an entity of one or more files, which are read by DISCO and possibly inserted into the final string. Each component can provide one or multiple of these substrings.
[include components.png here]

Of course, each component's output can be tailored according to the end user's needs, but that's another topic. Here, another concept of the components shall be mentioned: the one of component states. Each component can have one or more defined states. Let's take the Hadoop component for instance. [insert one component.png here] This component has two different states: HDFS and YARN. Both of them can be installed separately; if no resource manager is needed, then the YARN component can just be omitted. (For clarification: in DISCO, Hadoop has only one state and the entire stack is deployed when component Hadoop is requested) At this point, the question might arise why not to deploy two different components for Hadoop instead of one. The answer is simple: HDFS and YARN both are part of Hadoop and should therefore also be treated as one entity.

But there is another interesting aspect about states within a component, being the data exchange. If data of any kind is saved within a component, it's much easier to access it from inside the same component than from the outside. Plus: data is only writable from within a component - not from outside [components interacting.png] 