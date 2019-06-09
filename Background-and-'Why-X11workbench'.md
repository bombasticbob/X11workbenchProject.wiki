# Background

For many years now, there has been no really useful open source toolkit and framework for writing X11 applications that is truly cross-platform, specifically one that has the kind of 'ease of use' that the (older) Microsoft&reg; DevStudio&trade; 'wizards' have, and code editing tools themselves, with the integrated environment.

But don't even get me started on why you don't want to use VS Code&trade; for non-Windows development, beginning with the fact it's written with NodeJS and ending with the fact that it's STILL all "2D FLATTY FLATSO McFLATFACE" like so many OTHER things are done (wrongly) these days.

And yet, the tools that ARE out there, like IntelliJ and Eclipse (both written in Java), as well as VS Code, are cumbersome, slow, piggy with resources, and so on, and NOT NATIVE CODE.  And I want to be able to work on an EMBEDDED system, particularly headless ones and those with dedicated GUI screens that can't be used as a regular UI, using a GUI toolkit to edit and debug these applications within an integrated environment.  And an embedded system typically has a VERY small amount of RAM, a very small screen (if any), and not a whole lot of available disk space (and maybe no swap space at all).

Because of this, I believe that open source development for POSIX systems (in particular, Linux) has been inadvertently hampered, slowed down, discouraged, and so on.

Microsoft's current direction for Windows&trade;, deviating from the HIGHLY successful Windows '95 through XP and also 7, with their LATEST product offerings and built-in feature creep, gives further reason to explore OTHER directions for development tools and software development in general.  In other words, Microsoft's Windows&trade; operating system is DOOMED, because they're doing it WRONG, and have been for quite a while now.  But this eventual doom is staved off by a LACK of developer tools (and familiar cross-platform toolkits) for developers to use in order to create good software, quickly, for Linux or BSD, as an alternative to the Microsoft monopoly.

Additionally, I am somewhat frustrated with the existing editors on X11-based systems.  Editors like 'pluma' and 'gedit' both lack some of the IMPORTANT aesthetics that I want, specifically the ability to have 'virtual space', that is, scrolling past the end of a line.  Fortunately, their main features DO make them extremely useful, and so I have been using them anyway.  But they're still NOT integrated with the build system, nor the debugging system.  And some artifacts (like extra white space at the ends of lines) are just irritating (although pluma now comes with a plugin to deal with this obvious glaring deficiency).

# Language Choice

This project uses the 'C' programming language.  It was chosen for several reasons:
* Compatibility - nearly every operating system and CPU architecture has a C compiler available
* Popularity - the TIOBE index has often shown the C language as being the most popular, particularly when you add both 'C' and 'C++' together.  This is a fair comparison to Java, which usually shows up as the most popular.  Still, C and Java are very close in popularity and sometimes trade places.  And when given a really good cross-platform toolkit, I bet C will become even MORE popular.
* Simplicity - The biggest problem with 'object-oriented' code is 'object-hell'.  You don't need to start with 'Universe' to get to 'atom', diving through EVERY POSSIBLE COLLECTION along the way.  THAT kind of coding is inefficient, and also hard to use.  Java programs, from what I have seen, can easily descend into an abyss of lambda functions being unreadably passed into function arguments, nested within one another, so that nobody can figure out what it does, as well as the object ABuse I already mentioned.<br>
Simpler C language API functions and structures scale well, and when well thought out, clearly separate out the functionality into logical flows.  And if you really NEED all of that "collection nonsense", you can just write a wrapper that does it.  That's what '.Net' is, by the way... (and you can have all of the inefficiency that comes with it if that's what you want)


# Needs

What a proper IDE needs is as follows
* An editor that has 'virtual space', 'box select', and can also do 'search/edit/replace all' ONLY within a selection (or in multiple documents, as needed), and not always the entire document.
* An environment that allows you to easily add/remove source files, build (or re-build), and generate a distributable package
* An environment that allows you to do symbolic debugging while viewing the source.  edit/continue is optional, but a nice-to-have feature.
* An environment that allows you to include graphics, menus, dialog resources, and similar objects, and embed them within the code (i.e. no 'external files' or manifests).
* An environment that is CROSS-PLATFORM so that you can develop ONE source repository for ALL targeted platforms.  This would include POSIX systems (like Linux, BSD), Windows, and OSX, and whatever future system gets created.
* 'Code Wizards' that can generate a project's source files based on a 'typical' framework for that type of project.
* 'C' language compatibility, with possible C++ 'foundation class' wrappers.
* no overly-complicated APIs.  Keep it simple, and keep the source open.
* static linking by default.  No 'DLL Hell' nor 'dependency hell' if you ship a binary version.
* Compatibility libraries (such as an MFC-like class library) and resource tools that can be made use of to quickly port existing applications.

Such a development environment would make it VERY easy to target Linux, for example, as well as Windows.  It would ALSO be relatively easy to ship binary packages of your application without too much regard as to the system they run on.

Additionally, it is my general opinion that there are aspects of Microsoft's development environment that are getting "out of hand".  Many things that were easy to do in the version from 20+ years ago (DevStudio '98) have become unnecessarily "mousie-clickie" in nature, which actually started in the early 2000's.  No simple hotkeys for dialog box component properties.  Instead, it's a "property sheet" in a docked window, that requires excessive removing of hand from keyboard to make use of.  It's irritating, anti-productivity, and just, plain, wrong.  But I'm sure the VB and C-pound coders LOVE it.  Never mind what C and C++ coders think.  WE don't matter to them.

And so it goes, the need for a kind of 'Developer Studio' IDE, except that it works in the POSIX world, and is ALSO compatible with the Windows world.  Such an application SHOULD be EXACTLY what the POSIX world needs, to take over the dominance of Microsoft Windows on the desktop, to make it POSSIBLE for users to chose Linux instead of Windows, because the applications they want WILL NOW WORK IN LINUX.

Yes, some re-writes would be necessary for existing applications.  But I believe that by making it POSSIBLE to do EASILY, then people WILL do it.

And THIS is the reasoning behind the X11workbench:  to make an IDE that **I** would want to use, in hopes that others will, too.

