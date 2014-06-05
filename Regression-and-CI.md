####Overview 
SPMeta2 is a primary building block for custom SharePoint applications.

Initial artifact provision and further upgrade is fully covered by SPMeta2 API. Hence, having stable core and make sure that SPMeta2 API works as expected for SSOM, CSOM and O365 is a mission critical task.

Due SharePoint dependencies, the most reasonable approach for testing is splinting up library into several layers of tests: unit test and variety of integration tests. Unit tests are all about pure c# development, whereas integration tests work on the "real" SharePoint - creating real sites/webs/lists, configuring all required artifacts, asserting properties and other rules. 

####Unit tests
**** more information is coming up

####Regression tests
**** more information is coming up

#### Continuous integration 
SPMeta2 uses [appveyor CI online service](http://www.appveyor.com/) at https://ci.appveyor.com/project/avishnyakov/spmeta2

Current build status for the master branch: ![](https://ci.appveyor.com/api/projects/status/i96tsrq5xjdm4tu2)