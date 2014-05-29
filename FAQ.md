##### What is SPMeta2?
SPMeta2 is a fluent API for code-based SharePoint artifact provisioning. It is a .NET 4.5 library to provide fluent API for SharePoint 2013 artifact with SSOM/CSOM (JSOM coming up) for both on premise and O365 SharePoint instances.  

More details can be found here:
[What is SPMeta2?](https://github.com/SubPointSolutions/spmeta2/wiki)

##### How does it work?
You define c# object, for example field or content type, and SPMeta2 creates or updates defined artifact via CSOM/SSOM. SPMeta2 raises OnCreating/OnCreated event so that you can access current instance and adjust it as you need. 

More details can be found here: [How SPMeta2 Works ](https://github.com/SubPointSolutions/spmeta2/wiki/How-SPMeta2-Works)
##### Is it safe to use?
Absolutely. Been using internally for a year or so, and been using in production for both SharePoint 2013 and O365. New features, enhancements and bug-fixes are being committed every single day.

##### Which version of SharePoint does SPMeta2 support?
* SharePoint 2013 SP1 (SSOM/CSOM)
* SharePoint Online (CSOM)

##### Does SPMeta2 support SharePoint online and O365?
Yes, it does. It is done via CSOM. 

##### Does SPMeta2 support CSOM - client side side object model?
Yes, it does. Use [SPMeta2.CSOM.Foundation](https://www.nuget.org/packages/SPMeta2.CSOM.Foundation/) and [SPMeta2.CSOM.Standard](https://www.nuget.org/packages/SPMeta2.CSOM.Standard/) to get things done. 

##### Does SPMeta2 support SSOM - server side object model?
Yes, it does. Use [SPMeta2.SSOM.Foundation NuGet package](https://www.nuget.org/packages/SPMeta2.SSOM.Foundation/) to get things done. SPMeta2.SSOM.Standard is coming up.

##### Does SPMeta2 support JSOM - JavaScript object model?
Not yet. JSOM provision support is coming up implemented with TypeScript and SPTypeScript.

##### What can I provision with SPMeta2?
Here is the current list of the definitions which are supported by SPMeta2 library.
* SPMeta2.Definitions.ContentTypeDefinition
* SPMeta2.Definitions.ContentTypeFieldLinkDefinition
* SPMeta2.Definitions.ContentTypeLinkDefinition
* SPMeta2.Definitions.FeatureDefinition
* SPMeta2.Definitions.FieldDefinition
* SPMeta2.Definitions.FolderDefinition
* SPMeta2.Definitions.ListDefinition
* SPMeta2.Definitions.ListItemDefinition
* SPMeta2.Definitions.ListItemFieldValueDefinition
* SPMeta2.Definitions.ListViewDefinition
* SPMeta2.Definitions.ModuleFileDefinition
* SPMeta2.Definitions.PageDefinitionBase
* SPMeta2.Definitions.PropertyDefinition
* SPMeta2.Definitions.QuickLaunchNavigationNodeDefinition
* SPMeta2.Definitions.SecurityGroupDefinition
* SPMeta2.Definitions.SecurityGroupLinkDefinition
* SPMeta2.Definitions.SecurityRoleDefinition
* SPMeta2.Definitions.SecurityRoleLinkDefinition
* SPMeta2.Definitions.SiteDefinition
* SPMeta2.Definitions.SP2013WorkflowDefinition
* SPMeta2.Definitions.SP2013WorkflowSubscriptionDefinition
* SPMeta2.Definitions.UserCustomActionDefinition
* SPMeta2.Definitions.WebDefinition
* SPMeta2.Definitions.WebPartDefinition

##### Do do I setup additional propertied of the artifact?
SPMeta2 definitions store minimal set of properties required for artifact creation. It means that you cannot define most of the properties in the c# definition. 

To address that, SPMeta2 raises up OnCreating/OnCreated event so that you can access actual SharePoint object, for instance, SPField for SSOM or Field for CSOM and setup necessary properties: Required, Title, RichTextMode and the rest. Refer to SPMeta2.SSOM.Behaviours, SPMeta2.CSOM.Behaviours and unit test projects to get more insights.

##### Ho do I provision List Definition with SPMeta2?
You cannot provision several SharePoint artifacts via SPMeta2 or pure c# code. The following artifacts cannot be created via c# code, so SPMeta2 cannot provision them at all:
* Web Definition
* Web Templates
* List Definitions
* ...more to come here

The work around is to avoid creating and using such artifact at all. The cost of creating, maintaining and upgrading XML-based artifacts is just unbelievable, so do not create them. Consider other patterns and approaches to get things done.
* Web Definition and Web Templates - avoid them, create your own custom page to allow people create and setup sites
* List Definitions - avoid them, create your own custom page to allow people create and setup lists