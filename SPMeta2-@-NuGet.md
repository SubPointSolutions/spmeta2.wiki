SPMeta2 library is [available on NuGet](https://www.nuget.org/packages?q=spmeta2).

There are several packages to address specific project needs and manage 3rd part dependencies.
###Package version
The package version consist of four numbers as follow: <br/>
1.[year - 2014].[day of the year].[hour minutes]<br/>

For example: <br/>
1.0.147.1439 -> Tuesday, May 27 2014, 14:39 <br/>
1.0.146.1040 -> Monday, May 26 2014, 10:40<br/>
1.0.142.1248 -> Thursday, May 22 2014, 12:48<br/>

###Core packages
####SPMeta2.Core 
Package contains POCO definitions for SharePoint artifacts, common infrastructure, utils and base syntax for model tree construction. It is "pure" .NET library without any 3rd part dependencies on SharePoint.

The following dlls are delivered:
* SPMeta2.dll
* SPMeta2.Common.dll
* SPMeta2.Syntax.Default.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Core`

https://www.nuget.org/packages/SPMeta2.Core

###CSOM packages
####SPMeta2.CSOM.Foundation
Package contains CSOM implementation for model handlers and behaviors related to SharePoint Foundation edition.

The following dlls are delivered:
* SPMeta2.CSOM.dll
* SPMeta2.CSOM.Behaviours.dll

The following statement can be used to install package:
`Install-Package SPMeta2.CSOM.Foundation`

https://www.nuget.org/packages/SPMeta2.CSOM.Foundation

####SPMeta2.CSOM.Standard
Package contains CSOM implementation for model handlers and behaviors related to SharePoint Standard edition.

The following dlls are delivered:
* SPMeta2.CSOM.Standard.dll
* SPMeta2.CSOM.Standard.Behaviours.dll

The following statement can be used to install package:
`Install-Package SPMeta2.CSOM.Standard`

https://www.nuget.org/packages/SPMeta2.CSOM.Standard

###SSOM packages
####SPMeta2.SSOM.Foundation
Package contains SSOM implementation for model handlers and behaviors related to SharePoint Foundation edition.

The following dlls are delivered:
* SPMeta2.SSOM.dll
* SPMeta2.SSOM.Behaviours.dll

The following statement can be used to install package:
`Install-Package SPMeta2.SSOM.Standard`

https://www.nuget.org/packages/SPMeta2.SSOM.Foundation

####SPMeta2.SSOM.Standard
*** TO BE IMPLEMENTED ***

###Regression and testing packages
####SPMeta2.Regression.Core 
Package contains common infrastructure and helpers for regression testing. 

The following dlls are delivered:
* SPMeta2.Regression.dll
* SPMeta2.Regression.Common.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Regression.Core`

https://www.nuget.org/packages/SPMeta2.Regression.Core 

####SPMeta2.Regression.CSOM 
Package contains CSOM support required for regression testing. CSOM and O365 implementation are tested within provided infrastructure.

The following dlls are delivered:
* SPMeta2.Regression.CSOM.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Regression.CSOM`

https://www.nuget.org/packages/SPMeta2.Regression.CSOM

####SPMeta2.Regression.SSOM
Package contains SSOM support required for regression testing. SSOM is tested within provided infrastructure.

The following dlls are delivered:
* SPMeta2.Regression.SSOM.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Regression.SSOM`

https://www.nuget.org/packages/SPMeta2.Regression.SSOM