SPMeta2.Validation package has several important concepts which allows us to perform validation against models including:
* Property validation (required, not-null, in range, no spaces, etc.) 
* Collections validation (duplicated IDs, list URLs, name, etc.)
* Relationship validation (fields cannot be added to web parts, fields cannot be added to page, etc)

##Model validation service
Please refer to [How SPMeta2 Works](https://github.com/SubPointSolutions/spmeta2/wiki/How-SPMeta2-Works) article to get required background before moving forward.

Basic validation flow look like this:
```cs
        [TestMethod]
        public void ValidateModel()
        {
            var model = GetModel(); // construct your model here
            var validationService = new ModelValidationService();

            validationService.DeployModel(null, model);

            var validationResult = validationService.Result;

            foreach (var result in validationResult)
                Trace.WriteLine(result.Message);
        }
```
Let's be more specific and validate the following model:
```cs
        public void CanFindDuplicateFolders()
        {
            var validationService = new ModelValidationService();

            var model = SPMeta2Model
                .NewModel()
                .DummyWeb()
                .AddFolder(new FolderDefinition { Name = "test folder 1" })
                .AddFolder(new FolderDefinition { Name = "test folder 1 " });

            validationService.DeployModel(null, model);

            var validationResult = validationService.Result;

            foreach (var result in validationResult)
                Console.WriteLine(result.Message);
        }
```
The output would be:
```cs
Model definition of type [SPMeta2.Definitions.WebDefinition] cannot contain child of type [SPMeta2.Definitions.FolderDefinition].

Found duplicated property: [Name] with value: [test folder 1] for the type [FolderDefinition] and instancies:  
[SPMeta2.Definitions.FolderDefinition] 
[SPMeta2.Definitions.FolderDefinition]

Property [Name] of type [SPMeta2.Definitions.FolderDefinition] must not start with space.
Property [Name] of type [SPMeta2.Definitions.FolderDefinition] must not end with space.
```
Let's validate another model with fields definitions:
```cs
        public void CanFindDuplicateFieldIds()
        {
            var validationService = new ModelValidationService();
            var fieldId = Guid.NewGuid();

            var model = SPMeta2Model
                .NewModel()
                .DummyWeb()
                .AddField(new FieldDefinition
                {
                    Id = fieldId
                })
               .AddField(new FieldDefinition
                {
                    Id = fieldId
                });

            validationService.DeployModel(null, model);

            var validationResult = validationService.Result;

            foreach (var result in validationResult)
                Trace.WriteLine(result.Message);
        }
```
The output for this validation goes as following:
```cs
Model definition of type [SPMeta2.Definitions.WebDefinition] cannot contain child of type [SPMeta2.Definitions.FieldDefinition].

Found duplicated property: [Id] with value: [50947d01-e43a-444a-8a3b-9cfe33cbb50b] for the type [FieldDefinition] and instancies:  
[InternalName:[] Id:[50947d01-e43a-444a-8a3b-9cfe33cbb50b] Title:[]] 
[InternalName:[] Id:[50947d01-e43a-444a-8a3b-9cfe33cbb50b] Title:[]]

Property [Title] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Title] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [Title] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Description] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Group] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Group] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [Group] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [FieldType] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [FieldType] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [FieldType] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Title] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Title] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [Title] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Description] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [InternalName] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Group] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [Group] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [Group] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [FieldType] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
Property [FieldType] of type [SPMeta2.Definitions.FieldDefinition] must be not null and not empty string.
Property [FieldType] of type [SPMeta2.Definitions.FieldDefinition] must be string type.
```

With all that, Model validation service allows you to perform run-time against model, ensure that model can be provisioned and save tons of debugging and troubleshooting time.