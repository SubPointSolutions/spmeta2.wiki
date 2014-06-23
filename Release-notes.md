#### Upcoming release
* Breaking changes in BuiltInSiteFeatures (definitions were regenerated)
* Breaking changes in BuiltInWebFeatures (definitions were regenerated)
* Breaking changes on ModelServiceBase class: DeployModel/RetractModel methods receive ModelHostBase instance. 
<br/>
Use the following code to get provision up and running:
```
SSOMProvisionService _provisionService = new SSOMProvisionService();

_provisionService.DeployModel(SiteModelHost.FromSite(site), model);
_provisionService.DeployModel(WebModelHost.FromWeb(web), model);

 CSOMProvisionService _provisionService = new CSOMProvisionService();

_provisionService.DeployModel(SiteModelHost.FromClientContext(context), model);
_provisionService.DeployModel(WebModelHost.FromClientContext(context), model);
```
* Regression test reengineering 
* CI with appveyor.com at https://ci.appveyor.com/project/avishnyakov/spmeta2
* OnProvisioning/OnProvisioned events for model provision and adjusting
* SSOM handlers implementations: SP2013 workflow provision
* SSOM handlers implementations: SP2013 workflow subscription provision
* SSOM handlers implementations: web part provision based on web part XML
* SSOM handlers implementations: list item and list item value provision
* Various validation improvements
* BuiltInListDefinitions.Pages definition for "Pages" document library 
* Added BuiltInWebApplicationFeatures and BuiltInFarmFeatures classes
* Added BuiltInSiteContentTypeId (definitions were generated based on SharePoint site) 
#### 1.0.161.1059

* ContentType.DocumentTemplate and Web.SetupHomePage behavior for CSOM
* CI improvements - build and CSOM tests execution on https://ci.appveyor.com/project/avishnyakov/spmeta2
* Experimental support for web retraction 
```
 WithO365Context(SiteUrl, context =>
            {
                var model = SPMeta2Model
                    .NewWebModel(webDef, web =>
                    {

                    });

                new CSOMProvisionService().RetractModel(WebModelHost.FromClientContext(context), model);
            });
```
* Quick navigation provision fix on BDR#0 web template
* NewModel(), DummySite() and DummyWeb() obsolete, will be removed in further versions of SPMeta2 API.
Please use SPMeta2Model.NewSiteModel() and SPMeta2Model.NewWebModel() methods instead.
```
var model = SPMeta2Model
                    .NewWebModel(web =>
                    {
                        web
                            .AddList(ListModels.TestLibrary);
                     });
```
* Strong name for SSOM packages. SPMeta2 now can be used within *.wsp packages.
* Wiki page for SPMeta2.Validation - https://github.com/SubPointSolutions/spmeta2/wiki
* NuGet packages improvements (title, descriptions, tags, etc)