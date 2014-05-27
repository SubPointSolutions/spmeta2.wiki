SPMeta2 library is [available on NuGet](https://www.nuget.org/packages?q=spmeta2).

There are several packages to address specific project needs and manage 3rd part dependencies.

##Core packages
###SPMeta2.Core 
Package contains POCO definitions for SharePoint artifacts, common infrastructure, utils and base syntax for model tree construction. It is "pure" .NET library without any 3rd part dependencies on SharePoint.

The following dlls are delivered:
* SPMeta2.dll
* SPMeta2.Common.dll
* SPMeta2.Syntax.Default.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Core`

https://www.nuget.org/packages/SPMeta2.Core

##CSOM packages
###SPMeta2.CSOM.Foundation
Package contains CSOM implementation for model handlers and behaviors related to SharePoint Foundation edition.

The following dlls are delivered:
* SPMeta2.CSOM.dll
* SPMeta2.CSOM.Behaviours.dll

The following statement can be used to install package:
`Install-Package SPMeta2.CSOM.Foundation`

https://www.nuget.org/packages/SPMeta2.CSOM.Foundation

###SPMeta2.CSOM.Standard
Package contains CSOM implementation for model handlers and behaviors related to SharePoint Standard edition.

The following dlls are delivered:
* SPMeta2.CSOM.Standard.dll
* SPMeta2.CSOM.Standard.Behaviours.dll

The following statement can be used to install package:
`Install-Package SPMeta2.CSOM.Standard`

https://www.nuget.org/packages/SPMeta2.CSOM.Standard

##SSOM packages
###SPMeta2.SSOM.Foundation
Package contains SSOM implementation for model handlers and behaviors related to SharePoint Foundation edition.

The following dlls are delivered:
* SPMeta2.SSOM.dll
* SPMeta2.SSOM.Behaviours.dll

The following statement can be used to install package:
`Install-Package SPMeta2.SSOM.Standard`

https://www.nuget.org/packages/SPMeta2.SSOM.Foundation

###SPMeta2.SSOM.Standard
*** TO BE IMPLEMENTED ***

##Regression and testing packages
###SPMeta2.Regression.Core 
Package contains common infrastructure and helpers for regression testing. 

The following dlls are delivered:
* SPMeta2.Regression.dll
* SPMeta2.Regression.Common.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Regression.Core`

https://www.nuget.org/packages/SPMeta2.Regression.Core 

###SPMeta2.Regression.CSOM 
Package contains CSOM support required for regression testing. CSOM and O365 implementation are tested within provided infrastructure.

The following dlls are delivered:
* SPMeta2.Regression.CSOM.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Regression.CSOM`

https://www.nuget.org/packages/SPMeta2.Regression.CSOM

###SPMeta2.Regression.SSOM
Package contains SSOM support required for regression testing. SSOM is tested within provided infrastructure.

The following dlls are delivered:
* SPMeta2.Regression.SSOM.dll

The following statement can be used to install package:
`Install-Package SPMeta2.Regression.SSOM`

https://www.nuget.org/packages/SPMeta2.Regression.SSOM