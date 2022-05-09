
![Screenshot at 2022-05-09 09-56-02](https://user-images.githubusercontent.com/46386261/167460013-b6eac12e-de6b-4633-a113-43791eb697f7.png)
Welcome to the GMAT-1 wiki!
CSALT Dependency Configuration

CSALT requires installation of the code and build files for two additional third-party components: Boost (code only) and SNOPT (code and libraries).  The Boost code is downloaded automatically as part of the CMAKE configuration process. (See Step 3 of this guide.)  The SNOPT code and libraries should be placed in a folder named snopt7.  The dependency folder ("depends"), configured to include the CSALT dependencies, is shown in Figure 3. Note that some of the items in the depends folder do not appear until either (1) the configure.py script is run or (2) the CMAKE configuration process is run. (See Step 3 of this guide.)