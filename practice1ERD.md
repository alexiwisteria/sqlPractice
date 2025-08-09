```mermaid
erDiagram
    CUSTOMER ||--o{ SALE : "1..*"
    CUSTOMER {
        int CustomerID PK
        string FirstName
        string LastName
        string StreetAddress
        string City
        string State
        string PostalCode
        string Country
        string Phone
    }
    SALE ||--o{ SALEITEM : "1..*"
    SALE {
        int SaleID PK
        date SaleDate
        int CustomerID FK
        int Tax
        int Shipping
    }
    SALEITEM ||--o{ PRODUCT : "1..*"
    SALEITEM {
        int ProductID FK
        int SaleID FK
        int Quantity
        decimal SalePrice
    }
    PRODUCT ||--o{ MANUFACTURER : "1..*"
    PRODUCT {
        int ProductID PK
        string ProductName
        int ManufacturerID FK
        decimal Composition
        decimal ListPrice
        string Gender
        string Category
        string Color
        string Description
    }
    MANUFACTURER {
        int ManufacturerID PK
        string ManufacturerName
        string Address1
        string Address2
        string City
        string State
        string PostalCode
        string Phone
        string Fax
        string Contact
        string URL
    }
    INVENTORYITEM ||--o{ PRODUCT : "1..*"
    INVENTORYITEM {
        int ProductID FK
        int ItemSize
        int QtyOnHand
    }
    PURCHASEITEM ||--o{ PRODUCT : "1..*"
    PURCHASEITEM {
        int ProductID FK
        int ItemID PK
        int Quantity
        decimal PurchasePrice
    }
    EMPLOYEE ||--o{ PURCHASE : "1..*"
    EMPLOYEE {
        int EmployeeID PK
        string FirstName
        string LastName
        string Address
        string City
        string State
        string ZIP
        string Phone
        string ManagerID
        string SSN
        string EmailAddress
        date HireDate
    }
    SALARYEMPLOYEE ||--o{ EMPLOYEE : "1..*"
    SALARYEMPLOYEE {
        int EmployeeID PK
        decimal Wage
        int WorkHours
    }
    PURCHASE {
        int PurchaseID PK
        int PurchaseDate
        date ExpectedDeliveryDate
        int ManufacturerID FK
        int Shipping
    }
    ```