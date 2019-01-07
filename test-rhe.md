```cs
Module DemoRowPermissions1
{
    Entity Division
    {
        ShortString Name;
    }

    Entity Employee
    {
        ShortString UserName;
        Reference Division;
    }

    Entity Document
    {
        ShortString Title;
        DateTime Created { CreationTime; }
        Reference Division;

        RowPermissions
        {
            Allow WithinDivision 'context =>
                {
                    Guid myDivisionId = context.Repository.DemoRowPermissions1.Employee.Query()
                        .Where(e => e.UserName == context.UserInfo.UserName)
                        .Select(e => e.Division.ID)
                        .SingleOrDefault();
                    return item => item.Division.ID == myDivisionId;
                }';
        }
    }
}

SqlQueryable DocumentInfo
    "SELECT
        ID,
        Title2 = Title + '_2',
        Division2ID = DivisionID
    FROM
        DemoRowPermissions2.Document"
{
    Extends DemoRowPermissions2.Document;
    ShortString Title2;
    Reference Division2 DemoRowPermissions2.Division
    {
        SamePropertyValue 'Base.Division';
        
        // Old syntax, before Rhetos v2.10:
        // SamePropertyValue 'Base' DemoRowPermissions2.Document.Division;
    }

    RowPermissions { InheritFromBase; }
}

```