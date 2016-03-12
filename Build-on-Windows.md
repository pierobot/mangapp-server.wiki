###This hasn't been updated for mstch and opencv.

###Windows (Visual Studio)
I've tested and been able to compile on 2013 and 2015.
Install CMake for Windows if you haven't already. https://cmake.org/download/

For the sake of organization, create an easily accessible folder with the following structure:
```
mylibs
  icu (if not using precompiled)
    include
    lib
  boost (if not using precompiled)
    include
    lib
  openssl(if not using precompiled)
    include
    lib
  zlib
    include
    lib
  libzip
    include
    lib
  unrar
    include
      unrar
    lib
```
#####zlib
* Download zlib from http://zlib.net/. Once you've extracted the archive, go inside the folder, open the CMake GUI, point the source path to this directory. For the ``where to build`` path simply copy the source path and append ``/build`` to it. 
* Click ``Configure``. Set ``INSTALL_INC_DIR`` to ``mylibs/zlib/include`` and ``LIBRARY_OUTPUT_PATH`` to ``mylibs/zlib/lib``.
* Click ``Generate``. In the zlib folder you extracted, there should now be a folder named ``build``. Go into that and open ``zlib.sln``.
* Set the solution configuration to ``Release``.
* In the ``Solution Explorer`` you should see a project called ``zlibstatic``. Right-click it and click on ``Build``.</br>

#####libzip
* Download libzip from http://www.nih.at/libzip/. Once you've extracted the archive, go into the folder and then into ``lib``. 
* Open ``CMakeLists.txt``, find the following lines, and remove all the ``#`` characters: 
```
#ADD_LIBRARY(zipstatic STATIC ${LIBZIP_SOURCES} ${LIBZIP_EXTRA_FILES} ${LIBZIP_OPSYS_FILES})
#SET_TARGET_PROPERTIES(zipstatic PROPERTIES VERSION 3.0 SOVERSION 3 )
#TARGET_LINK_LIBRARIES(zipstatic ${ZLIB_LIBRARY})
#INSTALL(TARGETS zipstatic
#  RUNTIME DESTINATION bin
#  ARCHIVE DESTINATION lib
#  LIBRARY DESTINATION lib)
```
* Open the CMake GUI and supply it with the source directory. Add ``/build`` to the ``where to build the binaries`` path.
* Click ``Configure`` and an error should come up saying ``Could NOT find ZLIB (missing: ZLIB_LIBRARY ZLIB_INCLUDE_DIR)``. 
* You should see a bunch of red items in a list, look for ``ZLIB_LIBRARY``, click on it and then click on the ``...`` button to the right most side. Point it to ``mylibs/zlib/lib/zlibstatic.lib``. Find ``ZLIB_INCLUDE_DIR`` and point it to ``mylibs/zlib/include``.
* Click ``Configure`` once again. This time you should not get any errors.
* Click on ``Generate`` button.
* From the current libzip directory, go into the ``lib`` folder, and you should see ``zip.h``. Copy it to ``mylibs/libzip/include``.
* Go into the ``build`` directory and copy ``zipconf.h`` to ``/mylibs/libzip/include``.
* Go to the source path and into the ``build`` folder, and open the solution file ``libzip.sln``.
* Set the configuration type to Release.
* In the ``Solution Explorer`` you'll see a project called ``zipstatic``. Build it.
* Copy ``zipstatic.lib`` to ``/mylibs/libzip/lib``. </br>

#####unrar
* Download the unrar source from http://www.rarlab.com/rar_add.htm. Extract it. Go into the unrar folder and open ``UnRARDll.vcproj``.
* Change the configuration to Release.
* In the Solution Explorer, right click the UnRAR project, and click on Properties.
* Under ``General``, change the target extension to ``.lib`` and under ``Project Defaults``, the Configuration Type to ``Static library``.
* Build the library.
* Copy all the ``.hpp`` files to ``mylibs/unrar/include/unrar``, and copy ``UnRAR.lib`` to ``/mylibs/unrar/lib``.</br>

#####Boost and ICU
Google how to build Boost with ICU on Windows and copy the appropriate headers and libraries to their respective ``/lib/xxx/include`` and ``/lib/xx/lib`` path.</br>
If you've already build boost then create the environment variables ``BOOST_LIBRARYDIR`` and ``BOOST_ROOT`` and set them to their appropriate paths.</br>
If you do not want to build icu or boost from source, you can find precompiled libraries here:
* http://www.npcglib.org/~stathis/blog/precompiled-boost/
* http://www.npcglib.org/~stathis/blog/precompiled-icu/
* Make sure you download the **correct** version. </br>

#####OpenSSL
If you're building with TLS/SSL support, then you'll need the OpenSSL libraries and headers.</br>
Just like the above, you can obtain these precompiled from http://www.npcglib.org/~stathis/blog/precompiled-openssl/

#####mangapp-server
We now have all the library dependencies taken care of.
* Clone this repository somewhere, open the CMake GUI and point the source directory to it. Like before, add ``/build`` to the ``where to build the binaries`` path.
* Click on ``Configure`` and you'll get some errors. 
* Do the same as we did earlier and point each individual missing path to the appropriate ones we created in ``/mylibs``. For example, for ``ZLIB_INCLUDE_DIR`` set it to ``mylibs/zlib/include`` and set ``ZLIB_LIBRARY`` to ``mylibs/zlib/lib/zlibstatic.lib``
* Click on Generate and open ``mangapp-server.sln`` in the ``build`` directory.
* Set the configuration type to Release.
* Build the project and, if all went well, you should have a shiny ``mangapp-server.exe``.