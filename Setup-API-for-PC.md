### Steps to make the C++ code run on Microsoft Visual Studio 2017: 
* Create a new Visual C++ Windows Console Application project.
  ![](https://github.com/Mentalab-demo/DeveloperGuide/blob/master/figures/API_1.png)

* Go to the directory where the project is created. Delete the following files as we don’t need them because we would be adding our own files to the project:
  * Stdafx.cpp.
  * Stdafx.h.

* Copy the 'CMakelists.txt' file and 'include folder' from this [link](https://github.com/Mentalab-demo/DeveloperGuide/tree/master/cpp_API_base) to here. The folder would look like this:
  ![](https://github.com/Mentalab-demo/DeveloperGuide/blob/master/figures/API_2.png)

* Now, click on ‘show all files’ icon in the 'solution explorer'. It should list down the files we moved to this project. We have to add them to the project now. Please do this in the following way for all the new files:
  ![](https://github.com/Mentalab-demo/DeveloperGuide/blob/master/figures/API_3.png)

* Open the file ConsoleApplication#.cpp, delete the main function, and copy the main function from this [link](https://github.com/Mentalab-demo/DeveloperGuide/blob/master/cpp_API_base/main) to here. Also, add the line `system("pause");` before `return 0` statement. It makes sure the output window stays open as long as we want. Additionally, remove the header stdafx.h and insert the following headers in this file:
  * #include "include/explore.h".
  * #include "targetver.h".
  * #include <stdio.h>.
  * #include <tchar.h>.
  * #include <iostream>.
  * #include "include/data_parser.h".

* Since we want that all files of the project are able to find the header files in the ‘include’ folder, we add this path in the include additional directory. Go to your Project (ConsoleApplication#) properties (Project -> Properties -> Configuration Properties -> C/C++ -> General), and in the field 'Additional Include Directories', add path to your 'include folder'.
  ![](https://github.com/Mentalab-demo/DeveloperGuide/blob/master/figures/API_4.png)

* Due to the way the code is written, there is a warning due to some copy commands because it has the potential to intrude into some reserved memory of the system. More about this issue can be read [here](https://stackoverflow.com/questions/42003997/c-array-copy-showing-errors-in-vc%3E). For now, we are just ignoring it by doing the following:
  * Go to the properties of your C++ project.
  * Expand the "C/C++".
  * Advanced: Disable Specific Warnings: 4996.

* By default, the project comes with a precompiled header, which was stdafx.h. Since we deleted it, we have to turn off this default option. Please do this in order to achieve this:
  * In the 'Solution Explorer' pane of the project, right-click the 'project name' and then click 'Properties'.
  * In the left pane, click the C/C++ folder.
  * Click the 'Precompiled Headers' mode.
  * In the right pane, click 'Create/Use Precompiled Header', and then click 'Not Using Precompiled Headers'.

* The code should be running now!
