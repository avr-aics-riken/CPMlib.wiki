##

Overview of CPMlib - Cartesian Partition Manager library
------------------

CPMlib is a C++ class library to efficiently assist the development of unsteady physical 
simulators. This library provides functions such as the management of partitioned subdomains 
by domain decomposition method and wrapper functions for neighbor and global communications.

Prerequisite
------------
- MPI library
- Text parsing library

COPYRIGHT
---------
Copyright (C) 2012-2013 Institute of Industrial Science, The University of Tokyo.
All rights reserved.

LICENSE
-------
BSD (2-clause) License 

CONTRIBUTORS
------------
Kenji    Ono

Yasuhiro Kawashima

RELEASE
-------

### Version 1.0.9   `2013-05-02`
- Add a LISENCE file
- Correction of user's guide


### Version 1.0.8   `2013-04-03`
- Add ActiveSubdomain related files

- Add error codes

- Add header files, cpm_EndianUtil.h and cpm_PathUtil.h


### Version 1.0.6   `2012-08-25`
- Cancel REAL_TYPE

- Modification of instance process of TextParser class due to change of specification.


### Version 1.0.5   `2012-08-04`
- Improve redundant coding of the algorithm to determine the number of division automatically.


### Version 1.0.4   `2012-07-09`

- Modification of a cpm-uname shell script

- Add the description of compiler command of Fortran90（User's guide）


### Version 1.0.3   `2012-07-03`

- Add GetHostName() method

- Add GetBndIndexExtGc() method

- Add figures for index and coordinate origin（User's guide）

- Add the explanation of CPM Op，CPM Datatype（User's guide）


### Version 1.0.2   `2012-06-27`
- Add the explanation of asynchronous communication for user's guide

- Correction of domain decomposition information in a fie format

- Change the specification of cpm_ParaManager::VoxelInit

### Version 1.0.1   `2012-06-25`
- Change order of X_MINUS,...,Z_PLUS

### Version 1.0.0   `2012-06-18`
- Initial release