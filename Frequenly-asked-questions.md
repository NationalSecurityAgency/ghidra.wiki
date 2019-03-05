### When I run Ghidra, all I see is "Java runtime not found..."  How do I get Ghidra to run?

Download and install [OpenJDK 11](https://jdk.java.net/11/) and add its _bin_ directory to your system's PATH.  For detailed instructions on adding Java to your PATH, see the Ghidra Installation Guide.

### My system requires Java 8 (or another Java) to be on the PATH for other software to function correctly.  How can I get Ghidra to run without altering the PATH?

Ghidra uses an existing Java runtime on the PATH (Java 1.7 or later) to locate a version of Java that Ghidra supports (in this case, Java 11).  If Ghidra fails to find Java 11 in the standard locations, you will be prompted to enter the path to Java 11's installation directory.  Note that this path should be Java's installation directory (also called "java home"), not the _bin_ directory found within the installation directory.
