# Dependencies

| Name | Version | Download|
|------|---------|---------|
| Ghostscript| 9.23| [ghostscript](https://www.ghostscript.com/doc/9.23/Install.htm#Install_Windows) |
| Doxygen | 1.8.10 |[doxygen-1.8.10](https://sourceforge.net/projects/doxygen/files/rel-1.8.10/)|
| Graphviz| 2.38|[graphviz](https://bobswift.atlassian.net/wiki/spaces/GVIZ/pages/20971549/How+to+install+Graphviz+software)|
| Miketex | 2.9.6610 |[Miketex (and all packages)](https://miktex.org/howto/install-miktex)|
|Perl| 5.12.3 |[Perl](https://learn.perl.org/installing/windows.html)|
| CMake | 3.17.3 |[CMake](https://cmake.org/download/)|
| Python | 3.6+ | [Python](https://www.python.org/ftp/python/3.8.5/Python-3.8.5.tar.xz)|

Note:- Doxygen 1.8.10 is required for the building of documentation.
 
# Steps For Building Using Visual Studio

1. Checkout the current master branch of biogears

2. In the Solution Explorer in Visual Studio, search for either 'docs-stage-py', 'docs-prepare-py', or 'docs-doxygen-py'

* If they are not present, open CMake and ensure that the options to build Biogears_BUILD_WEBSITE are enabled, then configure and generate. After doing this visual studios should notify you that the solution has changed.

3. Run bg-cli with the arguments 'GENSTATES', 'VALIDATE all' (this one will likely take a few minutes), 'GENTABLES'. You should know these have run correctly if the folder 'validation' inside of the 'runtime' folder has a number of newly generated tables inside of it.

4. For installing the Python libraries to run the project create a virtual environment that will install required essential libraries with an essential version for you using 'venvcreate' target.

5. Execute the Visual Studio targets 'docs-stage-py', 'docs-prepare-py', and 'docs-doxygen-py'.

# Steps For Building In Linux System 

1. Install BioGears dependencies, start with CMake.
    
    ```
    tar -xf cmake-3.17.0.tar.gz
    cd cmake-3.17.0
    ./bootstrap --parallel=4 --prefix=/usr/local
    make -j4
    sudo make install
    ```
    Install other BioGears requirements.
    ```
    sudo apt-get install libeigen3-dev
    sudo apt-get install liblog4cpp5-dev
    sudo apt-get install libxerces-c-dev
    wget https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd_4.0.0-1_amd64.deb
    sudo dpkg -i xsd_4.0.0-1_amd64.deb
    ```
    
2. After the dependencies are installed we need to build Biogears core.

    ```
    cd /opt/biogears/
    git clone https://github.com/BioGearsEngine/core.git core
    cd core
    mkdir build; cd build
    cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr -DBiogears_BUILD_WEBSITE=ON ..
    ninja bg-scenario
    ```
    
3. Turn ON the CMake flags corresponding to website generation.

    ```
    Biogears_BUILD_WEBSITE:BOOL=ON
    ```
    
## Generate Plots 

1. a. For cloning the baselines you can clone [Biogears Baselines](https://github.com/BioGearsEngine/Baselines) which consists of appropriate data to generate plots inside biogears directory

    ```
    mkdir validation
    ```
    Inside validation folder paste Scenarios and UnitTests from a cloned directory by running
    ```
    git clone https://github.com/BioGearsEngine/Baselines.git
    ``` 
1. b. Alternatively, we can generate our baselines manually using the BioGears bg-cli utility
    ```
     cmake --build . --target bg-cli
    ```
    Then cd into your runtime directory and run cmd_bio three times, with the arguments 'GENSTATES', 'VALIDATE all' (this one will likely take a few hours), and 'GENTABLES'
    ```
    ../outputs/Release/bin/bg-cli GENSTATES
    ../outputs/Release/bin/bg-cli VALIDATE all
    ../outputs/Release/bin/bg-cli GENTABLES
    ```
    Then use bg-rebase.py to archive the results in the baseline directory.
    ```
    python /core/share/python/bg-rebase.py  archive -r --outdir Scenarios Scenario
    ```
    Then saving that inside validation directory which is in the same directory as core
    
2. After generating or cloning the baselines, run the following CMake targets out of your build directory.
    ```
    cmake --build . --target docs-prepare-py
    cmake --build . --target docs-doxygen-py
    cmake --build . --target docs-stage-py
    ```
    Alternatively, instead of running all targets individually, we can directly run
    ```
    cmake --build . --target docs-stage-py
    ```
    This will run all of the necessary targets such as bg-cli,docs-prepare-py,docs-doxygen-py,docs-stage-py required for generating the website in one go and the generated website can be viewed at :-
    ```
    /build/runtime/doc/output
    ```

## Common Issues

1. If the in text citations aren't producing links, check the following things.

* The Doxyfile in the directory from which "doxygen Doxyfile" is called (this should be biogears/core/build/runtime/doc/doxygen) has the variable CITE_BIB_FILES set to the name of the .bib file being used (BioGears.bib).

* Additionally Bibtex and Perl must be in your path, you can verify that they are simply by entering "bibtex" and "perl --version"

2. If the equations are not rendering correctly, check 'core/build/runtime/doc/doxygen/Doxyfile' and make sure that the setting 'USE_MATHJAX' is set to 'YES'.

3. Doxygen 1.8.10 is required otherwise the Documentation won't be created with somewhat required functionality. 

4. If we are getting the CMake Error Could NOT find Python3 (missing: Python3_EXECUTABLE Interpreter) try adding the architecture so that the correct interpreter Architecture version could be identified which can be added by setting the flag ``` -A x64 ``` while building.