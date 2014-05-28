SPMeta2 has several important concepts which allows us to define provision flow as follow:
* Define artifacts to be provisioned
* Define relationships between artifacts (build model)
* Provision model with SSOM or CSOM provision service
* Handle OnCreating/OnCreated events for each artifact defined to make additional tweaks

###Model definitions
SPMeta2 contains POCO C# classes for most of SharePoint artifacts - fields, content types, lists, pages, web part, feature and the rest. 

There are a few points around definitions:
* Definition stores the minimal set of properties required to create an instance of the artifact
* Definition tweaks are done within OnCreating/OnCreated event handlers
* Definition must be pure c# object 
* Definition should not have any references, only plain properties
* Definition must be able to be cloned

The base class is SPMeta2.Definitions.DefinitionBase and there are the following definitions per every SharePoint artifact:
*     SPMeta2.Definitions.ContentTypeDefinition
*     SPMeta2.Definitions.ContentTypeFieldLinkDefinition
*     SPMeta2.Definitions.ContentTypeLinkDefinition
*     SPMeta2.Definitions.FeatureDefinition
*     SPMeta2.Definitions.FieldDefinition
*     SPMeta2.Definitions.FolderDefinition
*     SPMeta2.Definitions.ListDefinition
*     SPMeta2.Definitions.ListItemDefinition
*     SPMeta2.Definitions.ListItemFieldValueDefinition
*     SPMeta2.Definitions.ListViewDefinition
*     SPMeta2.Definitions.ModuleFileDefinition
*     SPMeta2.Definitions.PageDefinitionBase
*     SPMeta2.Definitions.PropertyDefinition
*     SPMeta2.Definitions.QuickLaunchNavigationNodeDefinition
*     SPMeta2.Definitions.SecurityGroupDefinition
*     SPMeta2.Definitions.SecurityGroupLinkDefinition
*     SPMeta2.Definitions.SecurityRoleDefinition
*     SPMeta2.Definitions.SecurityRoleLinkDefinition
*     SPMeta2.Definitions.SiteDefinition
*     SPMeta2.Definitions.SP2013WorkflowDefinition
*     SPMeta2.Definitions.SP2013WorkflowSubscriptionDefinition
*     SPMeta2.Definitions.UserCustomActionDefinition
*     SPMeta2.Definitions.WebDefinition
*     SPMeta2.Definitions.WebPartDefinition

Here are some example field definitions:
```cs
 public static class FieldModels
    {
        #region properties

        public static FieldDefinition Contact = new FieldDefinition
        {
            Id = new Guid("{85C67EEA-5E3D-4DF3-AE8C-DC4D0A1D8BAC}"),
            Title = "Contact",
            InternalName = "spmetaCRM_Contact",
            FieldType = "Text",
            Group = ModelConsts.DefaultGroup
        };

        public static FieldDefinition Details = new FieldDefinition
        {
            Id = new Guid("{80F921C6-80C1-450B-A816-2D0C2FF1A173}"),
            Title = "Details",
            InternalName = "spmetaCRM_Details",
            FieldType = "Text",
            Group = ModelConsts.DefaultGroup
        };

        #endregion
    }
```
Here are a couple of content type definitions:
```cs
public class ContentTypeModels
    {
        #region properties

        public static ContentTypeDefinition Client = new ContentTypeDefinition
        {
            ParentContentTypeId = "0x01",
            Group = ModelConsts.DefaultGroup,
            Id = new Guid("{00AF00A1-9FBA-41D6-8E7F-DB37BCB1847B}"),
            Name = "CRM Client",
        };

        public static ContentTypeDefinition ClientDocument = new ContentTypeDefinition
        {
            ParentContentTypeId = "0x0101",
            Group = ModelConsts.DefaultGroup,
            Id = new Guid("{2EF91F5B-205E-4E5C-AA71-EFFBAF6717BD}"),
            Name = "CRM Document",
        };

        #endregion
    }
```
Here is a sample of some list definitions:
```cs
public static class ListModels
    {
        #region properties

        public static ListDefinition TestList = new ListDefinition
        {
            Title = "__Test Item List",
            Url = "TestItemList",
            TemplateType = 100,
            Description = "Test list to manage items",
            ContentTypesEnabled = true
        };

        public static ListDefinition TestLibrary = new ListDefinition
        {
            Title = "__Test Document Library",
            Url = "TestDocumentLibrary",
            TemplateType = 101,
            Description = "Test doc lib to manage docs",
            ContentTypesEnabled = true
        };

        public static ListDefinition TestLinksList = new ListDefinition
        {
            Title = "__Links List",
            Url = "TestLinksList",
            TemplateName = "Links",
            Description = "Test links list",
            ContentTypesEnabled = true
        };

        #endregion
    }
```
Finally, a few web definitions to look at:
```cs
public static class WebModels
    {
        #region properties

        public static WebDefinition Projects = new WebDefinition
        {
            Title = "Projects",
            Description = "Some project site",
            WebTemplate = "STS#0",
            Url = "projects"
        };

        public static WebDefinition Teams = new WebDefinition
        {
            Title = "Teams",
            Description = "Some team site",
            WebTemplate = "STS#0",
            Url = "teams"
        };

        #endregion
    }
```

###Model
Having definition is not enough. In order to provision artifacts, we need to know how the are related to each other: which fields are to be added to a content type, which lists are to be added to the list, and which list should be added to the web.

In nutshell, all SharePoint artifacts are related and this relationship can be expressed by tree. To address that, SPMeta2 has SPMeta2.Models namespace with SPMeta2.Models.ModelNode class. ModelNode represents a tree node and stores the Value, ChildNodes and events.

So how do we define a web with a list using SPMeta2?
Here is a sample with link to the previous web and list models. SPMeta2Model class is just a helper which works with ModelNode internally and provides readable syntax.

```cs
        public void CanDeployListModels() //For easier testing, we run our code in a Unit Test, hence the Can prefix on the function name
        {
            var model = SPMeta2Model
                            .NewModel()
                            .AddWeb(WebModels.Projects)
                            .WithLists(lists =>
                            {
                                lists
                                    .AddList(ListModels.TestLibrary)
                                    .AddList(ListModels.TestList)
                                    .AddList(ListModels.TestLinksList);
                            });
        }
```
Get used to method chaining, we'll be using that a lot.

So how about we take it to the next level and define fields and content types in our model?
As easy as that, take a look:
```cs
public void CanDeployListModels()
        {
            var model = SPMeta2Model
                            .NewModel()
                            .AddWeb(WebModels.Projects)
                            .WithFields(fields =>
                            {
                                fields
                                    .AddField(FieldModels.Contact)
                                    .AddField(FieldModels.Details);
                            })
                            .WithContentTypes(contentTypes =>
                            {
                                contentTypes
                                    .AddContentType(ContentTypeModels.CustomItem)
                                    .AddContentType(ContentTypeModels.CustomDocument);
                            })
                            .WithLists(lists =>
                            {
                                lists
                                    .AddList(ListModels.TestLibrary)
                                    .AddList(ListModels.TestList)
                                    .AddList(ListModels.TestLinksList);
                            });
        }
```
Finally, let's add fields to the content types and content types to the list?
Actions and extensions methods make this happen in easy way:
```cs
        public void CanDeployListModels()
        {
            var model = SPMeta2Model
                            .NewModel()
                            .AddWeb(WebModels.Projects)
                            .WithFields(fields =>
                            {
                                fields
                                    .AddField(FieldModels.Contact)
                                    .AddField(FieldModels.Details);
                            })
                            .WithContentTypes(contentTypes =>
                            {
                                contentTypes
                                    .AddContentType(ContentTypeModels.CustomItem, contentType =>
                                    {
                                        contentType
                                            .AddContentTypeFieldLink(FieldModels.Contact);
                                    })
                                    .AddContentType(ContentTypeModels.CustomDocument, contentType =>
                                    {
                                        contentType
                                            .AddContentTypeFieldLink(FieldModels.Contact)
                                            .AddContentTypeFieldLink(FieldModels.Details);
                                    });
                            })
                            .WithLists(lists =>
                            {
                                lists
                                    .AddList(ListModels.TestLibrary, library =>
                                    {
                                        library
                                            .AddContentTypeLink(ContentTypeModels.CustomDocument)
                                            .AddContentTypeLink(ContentTypeModels.CustomChildDocument);
                                    })
                                    .AddList(ListModels.TestList, testList =>
                                    {
                                        testList
                                            .AddContentTypeLink(ContentTypeModels.CustomItem);
                                    })
                                    .AddList(ListModels.TestLinksList);
                            });
        }
```

Don't forget to use SPMeta2.Syntax.Default.dll as most of the extension methods come within SPMeta2.Syntax.Default namespace.

###Model provision
Once we have specified SharePoint artifact with POCO objects and created a model to reflect relationships between artifacts - we ready to provision our model to SharePoint via SSOM or CSOM. (CSOM is currently the recommended method, as it is compatible with SharePoint Online)

SPMeta2 defines SPMeta2.Services.ModelServiceBase for provision routines. ModelServiceBase service contains a pair of DeployModel/RetractModel methods which are supposed to be an entry point for provision operation.

Making the next step, there are SPMeta2.CSOM.dll and SPMeta2.SSOM.dll which contain specific ModelServiceBase implementation for SSOM and CSOM. They are:
* SPMeta2.CSOM.Services.CSOMProvisionService
* SPMeta2.SSOM.Services.SSOMProvisionService

Here is a sample to be used to deploy your model via CSOM:
```cs
public void CanDeployListModelsWithCSOM()
        {
            // construct your model tree as per samples
            var model = GetWebModel();

            using (var context = new ClientContext(webUrl))
            {
                var povisionService = new CSOMProvisionService();
                povisionService.DeployModel(WebModelHost.FromClientContext(context), model);
            }
        }
```
Here is a sample to be used to deploy your model via SSOM:
```cs
public void CanDeployListModelsWithSSOM()
        {
            // construct your model tree as per samples
            var model = GetWebModel();

            using (var site = new SPSite(webUrl))
            {
                using (var web = site.OpenWeb())
                {
                    var povisionService = new SSOMProvisionService();
                    povisionService.DeployModel(web, model);
                }
            }
        }
```
###Model provision events - OnCreating/OnCreated
As model definitions contain only minimal set of properties to be able to create SharePoint artifacts, there is often a need to setup additional properties before or after artifact is being created/provisioned.

Every tree node stores particular definition and set of OnCreating/OnCreated events which are raised by SPMeta2 before/after artifact provision. These events allow us to get instance of the particular SharePoint artifact and setup its properties. This gives maximum flexibility to cover all possible cases we may have.

Also, within CSOM provision we have an instance of Microsoft.SharePoint.Client.Field, and for SSOM we have a Microsoft.SharePoint.SPField instance. The same goes for other SharePoint artifacts depending on whether CSOM or SSOM is used.

Finally, let's take a look at how we may adjust fields within CSOM provision.
We use OnCreated even handler on ModelNode to attach our code after the field has been provisioned. This allows us to get typed access to the field instance and, finally, setup all properties we would like.
````cs
 public void CanDeployListModels()
        {
            var model = SPMeta2Model
                            .NewModel()
                            .AddWeb(WebModels.Projects)
                            .WithFields(fields =>
                            {
                                fields
                                    .AddField(FieldModels.Contact, contactField =>
                                    {
                                        contactField.OnCreated((FieldDefinition FieldDefinition, Microsoft.SharePoint.Client.Field spField) =>
                                        {
                                            spField.Required = true;
                                            spField.Hidden = false;
                                            spField.Title = "Group contact";

                                        });
                                    })
                                    .AddField(FieldModels.Details);
                            });

        }
```
Also, there is another way to setup SharePoint artifact properties in more readable way.
MakeTitle/MakeHidden/MakeRequired are just extension methods implemented for the Field class inside SPMeta2.CSOM.Behaviours.dll. 

Adding more methods such as MakeChoices, MakeLookupConnectionToList or MakeConnectionToTermSet allows us to make more readable code, reuse complex implementation across projects and just stop reinvent the wheel. It is strongly recommended to use or create MakeXXX extension methods for SharePoint artifact you may need.

```cs
public void CanDeployListModels()
        {
            var model = SPMeta2Model
                            .NewModel()
                            .AddWeb(WebModels.Projects)
                            .WithFields(fields =>
                            {
                                fields
                                    .AddField(FieldModels.Contact, contactField =>
                                    {
                                        contactField.OnCreated((FieldDefinition FieldDefinition, Microsoft.SharePoint.Client.Field spField) =>
                                        {
                                            spField
                                                .MakeTitle("Group contact")
                                                .MakeHidden(true)
                                                .MakeRequired();
                                        });
                                    })
                                    .AddField(FieldModels.Details);
                            });

        }
```