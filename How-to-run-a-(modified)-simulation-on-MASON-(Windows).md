This is a step-by-step instruction on how to run an own or modified simulation on MASON under Windows. 

1. Download MASON framework `.zip` at [MASON Website](http://cs.gmu.edu/~eclab/projects/mason/)
2. Download additional libraries necessary for compiling own simulations (same site)
3. Extract the `mason` directory into your working directory
4. Extraxt the jar files from the libaries `.zip` to `mason/jar/`
5. Make sure you have a JDK installed, otherwise head to [Java SE's Website](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
6. Set the java classpath variable to `mason/jar/` (for more info, check [Oracle Classpath Tutorial](http://docs.oracle.com/javase/7/docs/technotes/tools/windows/classpath.html))
7. Head to the mason/sim/app directory and create your project. You can find a number of tutorials in that folder, too.
8. Compile the project with `javac *.java`
9. Head to the `mason` main directory and run your program with `java sim.app.yourproject.yourprogram`

