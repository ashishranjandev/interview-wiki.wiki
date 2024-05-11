

## Database Design

```mermaid
erDiagram
    User ||--o{ UserPermission : has
    User {
        string UserID
        string Username
        string Email
        string Password
    }
    UserPermission {
        string UserPermissionID
        string UserID
        string PermissionID
    }
    Permission {
        string PermissionID
        string PermissionName
        string Description
    }
    Project ||--o{ Epic : has
    Project {
        string ProjectID
        string ProjectName
        string Description
    }
    Epic {
        string EpicID
        string ProjectID
        string EpicName
        string Description
        datetime StartDate
        datetime EndDate
    }
    Project ||--o{ Issue : has
    IssueType ||--o{ Issue : has
    Issue {
        string IssueID
        string ProjectID
        string EpicID
        string IssueTypeID
        string Summary
        string Description
        string Priority
        string Status
        string AssigneeID
        string ReporterID
        datetime CreatedDate
        datetime UpdatedDate
        datetime DueDate
    }
    IssueType {
        string IssueTypeID
        string TypeName
        string Description
    }

```