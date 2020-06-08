# Part 1: Dependencies

1. [32 bit ghostscript](https://www.ghostscript.com/doc/9.23/Install.htm#Install_Windows)

2. [doxygen-1.8.10 (must be 1.8.10)](http://www.doxygen.nl/manual/install.html)

3. [graphviz](https://bobswift.atlassian.net/wiki/spaces/GVIZ/pages/20971549/How+to+install+Graphviz+software)

4. [Miketex (and all packages)](https://miktex.org/howto/install-miktex)

5. [Perl](https://learn.perl.org/installing/windows.html)

# Part 2: Steps

1. Checkout the current master branch of biogears

2. In the Solution Explorer in Visual Studio, search for either 'docs-stage', 'docs-prepare', or 'docs-doxygen'

* If they are not present, open CMake and ensure that the options to build Biogears_BUILD_JAVATOOLS and Biogears_BUILD_DOCUMENTATION are enabled, then configure and generate. After doing this visual studios should notify you that the solution has changed.

3. Run cmd_bio several times with the arguments 'GENSTATES', 'VALIDATE all' (this one will likely take a few hours), 'GENTABLES'. You should know these have run correctly if the folder 'validation' inside of the 'runtime' folder has a number of newly generated tables inside of it.

4. Execute the Visual Studio targets 'docs-stage', 'docs-prepare', and 'docs-doxygen'.

## Building in Linux System 

1. We need to install dependencies first for installing the depndencies we first need to ensure CMake is installed.

    For installing [CMake 3.17.0](https://cmake.org/download/) in our case
    
    ```
    tar -xf cmake-3.17.0.tar.gz
    cd cmake-3.17.0
    ./bootstrap --parallel=4 --prefix=/usr/local
    make -j4
    sudo make install
    ```
    Certain requirements are needed:-
    ```
    sudo apt-get install libeigen3-dev
    sudo apt-get install liblog4cpp5-dev
    sudo apt-get install libxerces-c-dev
    wget https://www.codesynthesis.com/download/xsd/4.0/linux-gnu/x86_64/xsd_4.0.0-1_amd64.deb
    sudo dpkg -i xsd_4.0.0-1_amd64.deb
    ```
    
2. After the dependencies are installed we need to build Biogears core

    ```
    cd /opt/biogears/
    git clone https://github.com/BioGearsEngine/core.git core
    cd core
    mkdir build; cd build
    cmake -G "Ninja" -DCMAKE_INSTALL_PREFIX=/opt/biogears/usr \
                 -DBiogears_BUILD_JAVATOOLS=OFF \
                 -DBiogears_BUILD_HOWTOS=OFF \
                 ..
    ninja scenario_driver
    ```
    
3. Then turn ON certain flags to build website inside build/CMakeCache.txt file after building the core

    ```
    Biogears_BUILD_DOCUMENTATION:BOOL=ON
    Biogears_BUILD_WEBSITE:BOOL=ON
    Biogears_BUILD_JAVATOOLS:BOOL=ON
    ```
4. So, in order to generate the website inside the build folder we need to run

    ```
    sudo ../gen-website 
    ```
    Or we can run targets manually by:- 
    ```
    sudo ninja docs-prepare
    sudo ninja docs-doxygen
    sudo ninja docs-stage
    ```
This will generate the website our website that is generated can be viewed in 
    ```
    /build/runtime/doc/output
    ```
    
### To Generate Plots 

1. For cloning the baselines you can clone [Biogears Baselines](https://github.com/BioGearsEngine/Baselines) which consists of appropriate data to generate plots inside biogears directory

    ```
    mkdir validation
    ```
    Inside validation folder paste Scenarios and UnitTests from cloned directory by runnning
    ```
    git clone https://github.com/BioGearsEngine/Baselines.git
    ``` 
    For generating the baselines manually 
    ```
    sudo ninja cmd_bio
    ```
    Then we need to go to runtime dir 
    ```
    ../outputs/Release/bin/cmd_bio GENSTATES
    ```
    Then we need to Validate all data
    ```
    ../outputs/Release/bin/cmd_bio VALIDATE all
    ```
    Then we need to archive those baseline directory which can be done by
    ```
    python /core/share/python/bg-rebase.py  archive -r --outdir Scenarios Scenario
    ```
    Then saving that inside validation directory which is in same directory as core
    
2. After generating all the baselines run

    ```
    sudo ../gen-website 
    ```
    Or we can run targets manually by:- 
    ```
    sudo ninja docs-prepare
    sudo ninja docs-doxygen
    sudo ninja docs-stage
    ```
    This will generate the website our website that is generated can be viewed in 
    ```
    /build/runtime/doc/output
    ```

## Common Issues

1. If the in text citations aren't producing links, check the following things.

* The Doxyfile in the directory from which "doxygen Doxyfile" is called (this should be biogears/core/build/runtime/doc/doxygen, however you can verify this by checking biogears/core/projects/java/biogears/CMakeLists.txt) has the variable CITE_BIB_FILES set to the name of the .bib file being used (BioGears.bib).

* Additionally Bibtex and Perl must be in your path, you can verify that they are simply by entering "bibtex" and "perl --version"

2. If the equations are not rendering correctly, check 'core/build/runtime/doc/doxygen/Doxyfile' and make sure that the setting 'USE_MATHJAX' is set to 'YES'.

3. If while generating plots it's showing Exception in thread "main" java.awt.AWTError then we need to replace the following statement inside projects/java/biogears/CMakeLists.txt
    ```
    set (allocation_args "-Xms64M" "-Xmx1G" "-Xmn64M" "-Xss4m")
    ```
    By this statement
    ``` 
    set (allocation_args "-Xms64M" "-Xmx1G" "-Xmn64M" "-Xss4m" "-Djava.awt.headless=true") 
    ```