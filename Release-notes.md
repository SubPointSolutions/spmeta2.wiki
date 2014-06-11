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
