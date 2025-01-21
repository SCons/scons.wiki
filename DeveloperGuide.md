# SCons Developer Guide

This is the SCons Developer Guide.  Start here to [learn how to contribute to SCons](DevGuide-Introduction) and understand how it works under the hood.

* [Introduction](DevGuide-Introduction)
* Getting the source
    * `git clone https://github.com/SCons/scons.git`
    * [Source tree organization](DevGuide-SourceWalkThrough) 
* Hacking on the source
    * META: do you really need to?
        * [Writing builders](ToolsForFools), wrappers, and subclassing (don't need to change source)
        * Using `site_scons` for extensions
    * [Running from the source tree](Running-SCons-from-your-git-sandbox)
    * [DebuggingScons](DebuggingScons)
* Contributing
    * [Mailing lists](http://www.scons.org/lists.html) (hammering out an idea before jumping in)
    * [Documentation](DevGuide-Documentation)
    * [Writing and debugging tests](DevGuide-TestingMethodology)
    * [git workflows](GitWorkflows), explains how to work with git to submit your patches
    * [SConsBuildRequirements](SconsBuildRequirements), which packages you need for a full build
    * [Packaging](ReleaseHOWTO/SimplifiedReleaseProcedure)
* [Architecture](DevGuide-ArchitectureOverview)
    * [Installation](DevGuide-Installation) (the way SCons is meant to be found)
    * [Nodes](DevGuide-Nodes) (Dir, File, Value, ...)
    * [Signatures](DevGuide-Signatures)
    * Determining configuration
    * Environments and what they encapsulate
    * Tools
    * Building blocks for scripting (Commands, Actions, Builders, Emitters, ...)
    * [Scanners](Scanners)
    * Parsing the SConscripts
    * Node management (building the DAG)
    * [TaskMaster](DevGuide-TaskMaster)
        * Running the DAG
        * Scanning for implicit dependencies
        * Dealing with signatures
* [Overview of Modules and Classes](DevGuide-Classes)
* Improvement ideas
    * [SummerOfCodeIdeas](SummerOfCodeIdeas)

Other resources:

* The [man page](http://www.scons.org/doc/HTML/scons-man.html), especially the [Extending SCons](http://www.scons.org/doc/HTML/scons-man.html#extending_scons) section.
* Be sure to check out the [developer guidelines](http://scons.org/guidelines.html)
* [JavaSupport](JavaSupport)
* [LatexSupport](LatexSupport) (and TeX)
* [VisualizeDependencies](VisualizeDependencies) - display of large source graphs (DOT format) with yEd
* [WhySconsIsNotSlow](WhySconsIsNotSlow) - runtime and speedup analysis


---

**This is a work in progress.**

Items to add:

* More information on .sconsign file.

