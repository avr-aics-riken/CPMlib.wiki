Cartesian Partition Manager library is a C++ class library to efficiently assist the development of unsteady physical simulators. This library provides functions such as the management of partitioned subdomains 
by domain decomposition method, wrapper functions for neighbor and global communications and other utilities to help building applications.


Contributors
------------
- Kenji    Ono
- Yasuhiro Kawashima


Copyright
---------
Copyright (C) 2012-2014 Institute of Industrial Science, The University of Tokyo.
All rights reserved.

Copyright (C) 2014 Advanced Institute for Computational Science, RIKEN.
All rights reserved.


License
-------
BSD (2-clause) License  http://en.wikipedia.org/wiki/BSD_licenses


Software Requirement
--------------------
- MPI library
- Text parsing library


Release
-------

- Version 1.2.2   `2014-05-19`
 - suppress f90 example

- Version 1.2.1   `2014-03-19`
 - enhance algorithm of domain decomposition

- Version 1.2.0   `2014-03-13`
 - bug fix for 1.1.9

- Version 1.1.9   `2014-03-12`
 - enhance domain decomposition algorithm

- Version 1.1.8   `2014-03-12`
 - update domain decomposition algorithm

- Version 1.1.7   `2014-03-04`
 - change output format for cpm-config --version

- Version 1.1.6   `2014-02-11`
 - update configure.ac to add CC

- Version 1.1.5   `2013-10-30`
 - update chk-uname, add Marvericks

- Version 1.1.4   `2013-10-02`
 - modify configure.ac for CPM special flag

- Version 1.1.3   `2013-10-02`
 - include mpi.h before stdio.h to suppress error message #error "SEEK_SET is #defined but must not be for the C++ binding of MPI"

- Version 1.1.2   `2013-07-20`
 - Change policy to display version information

- Version 1.1.1   `2013-07-13`
 - Update configure.ac for link issue for GNU compiler

- Version 1.1.0   `2013-07-12`
 - Edit configure.ac for a wrapper compiler, change install option

- Version 1.0.12  `2013-06-29`
 - update README,...

- Version 1.0.11  `2013-06-27`
 - Change configure.ac
  - TP_CFLAGS=`$TP_DIR/bin/tp-config --cflags`
  - TP_LDFLAGS=`$TP_DIR/bin/tp-config --libs`
  - remove TP_LIBS from configure.ac & cpm-config.in
  - PM_CFLAGS=`$PM_DIR/bin/pm-config --cflags`
  - PM_LDFLAGS=`$PM_DIR/bin/pm-config --libs`
  - remove PM_LIBS from configure.ac & cpm-config.in

- Version 1.0.10  `2013-06-27`
 - Add PMlib option to configure.
 - Correction of manual.
 - Correction of TextParser archive name -lTP.
 - Correction of cpm-config.
 - Correction of config_cpm.sh
 - Change archive name to libCPM.a

- Version 1.0.9   `2013-05-02`
 - Add a LISENCE file
 - Correction of user's guide

- Version 1.0.8   `2013-04-03`
 - Add ActiveSubdomain related files
 - Add error codes
 - Add header files, cpm_EndianUtil.h and cpm_PathUtil.h


- Version 1.0.6   `2012-08-25`
 - Cancel REAL_TYPE
 - Modification of instance process of TextParser class due to change of specification.

- Version 1.0.5   `2012-08-04`
 - Improve redundant coding of the algorithm to determine the number of division automatically.

- Version 1.0.4   `2012-07-09`
 - Modification of a cpm-uname shell script
 - Add the description of compiler command of Fortran90（User's guide）


- Version 1.0.3   `2012-07-03`
 - Add GetHostName() method
 - Add GetBndIndexExtGc() method
 - Add figures for index and coordinate origin（User's guide）
 - Add the explanation of CPM Op，CPM Datatype（User's guide）


- Version 1.0.2   `2012-06-27`
 - Add the explanation of asynchronous communication for user's guide
 - Correction of domain decomposition information in a fie format
 - Change the specification of cpm_ParaManager::VoxelInit

- Version 1.0.1   `2012-06-25`
 - Change order of X_MINUS,...,Z_PLUS

- Version 1.0.0   `2012-06-18`
 - Initial release 


Experimental branch
-------------------
- Version 1.0.13   `2013-06-29`
 - Introduce a function to decide the number of division size of a computational domain. This method is pure virtual function.
 - virtual int DecideGregion();
 - @todo Implementation of example. The division method is taken from FFVC.