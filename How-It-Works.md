SPMeta2 has several important concepts which allows us to define provision flow as follow:
* Define artifacts to be provisioned
* Define relationships between artifacts (build model)
* Provision model with SSOM or CSOM provision service
* Handle OnCreating/OnCreated events per every artifact defined to make additional tweaks

###POCO definitions
SPMeta2 contains POCO C# classes for most of SharePoint artifacts - fields, content types, lists, pages, web part, feature and the rest. 

There are a few points around definitions:
* Definition stores minimal set of proprieties required to create an instance of the artifact
* Definition tweaks are done within OnCreating/OnCreated event handlers
* Definition must be pure c# object 
* Definition should not have any references, only plain propeties
* Definition must be able to be cloned

The base class is SPMeta2.Definitions.DefinitionBase and there are following definitions per every SharePoint artifact:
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

Here is a sample of field definitions:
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
Here is a sample of content type definition:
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