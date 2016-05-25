# CloudBread Table Lists
* [Member table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Admin Member Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Member Item Purchase Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Item List Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Member Items Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Member Game Info Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Member Game Info Stage Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Gift Depository Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)
* [Notice Table](https://github.com/CloudBreadProject/CloudBread/wiki/CloudBread-database-design#memberaccountblocklog-table)

* [Member Account Block Log Table](##memberaccountblocklog-table)


##Member table
<sub>Column name</sub>|<sub>Logical type</sub>|<sub>Physical Type</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Note</sub>
---|---|---|---|---|---|
<sub>MemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>PK, NC Index</sub>|<sub></sub>|<sub>MemberID</sub>
<sub>MemberPWD</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub></sub>|<sub></sub>|<sub>CloudBread v2 is using external authentication provider(Facebook, Twitter, Microsoft ID, Google ID).</sub>
<sub>EmailAddress</sub>|<sub>string</sub>|<sub>nvarchar(450)</sub>|<sub>NC Index, Unique</sub>|<sub></sub>|<sub>Email address</sub>
<sub>EmailConfirmedYN</sub>|<sub>bool</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub>N</sub>|<sub>Email address confirm flag</sub>
<sub>PhoneNumber1</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Phone number1</sub>
<sub>PhoneNumber2</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Phone number1</sub>
<sub>PINumber</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>SSN PI number</sub>
<sub>Name1</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Name1</sub>
<sub>Name2</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Name2</sub>
<sub>Name3</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Name3</sub>
<sub>DOB</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>YYYYMMDD</sub>
<sub>RecommenderID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub></sub>|<sub></sub>|<sub>Recursive - recommended MemberID</sub>
<sub>MemberGroup</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Admin page management purpose.</sub>
<sub>LastDeviceID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Last login device ID</sub>
<sub>LastIPaddress</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>Last login IP address</sub>
<sub>LastLoginDT</sub>|<sub>datetime</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>Last login datetime</sub>
<sub>LastLogoutDT</sub>|<sub>datetime</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>Last logout datetime</sub>
<sub>LastMACAddress</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>Last login MAC address</sub>
<sub>AccountBlockYN</sub>|<sub>bool</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Account blocked flag</sub>
<sub>AccountBlockEndDT</sub>|<sub>datetime</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>Account block expire date</sub>
<sub>AnonymousYN</sub>|<sub>bool</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Using anonymous login flag</sub>
<sub>3rdAuthProvider</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>3rd party authentication provider name</sub>
<sub>3rdAuthID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>3rd party authentication ID</sub>
<sub>3rdAuthParam</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub></sub>|<sub></sub>|<sub>3rd party authentication related parameter</sub>
<sub>PushNotificationID</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Push registration ID</sub>
<sub>PushNotificationProvider</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub></sub>|<sub></sub>|<sub>Push provider</sub>
<sub>PushNotificationGroup</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub></sub>|<sub></sub>|<sub>Push group(tag purpose)</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>TimeZoneID</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub>NE</sub>|<sub>Korea Standard Time</sub>|<sub>Member UTC convert purpose TimeZone. https://msdn.microsoft.com/en-us/library/gg154758.aspx</sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1) </sub>|<sub>NE</sub>|<sub>N</sub>|<sub>Hide YN flag - admin purpose</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>Delete YN flag - admin purpose - make actual deletion in monthly batch</sub>
<sub>CreatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index / NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>Data created datetime</sub>
<sub>UpdatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>Last data modified datetime</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Data from region - Reserved for "Cirrus" project - global data replication purpose</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Processed datetime - Reserved for "Cirrus" project - global data replication purpose

##AdminMember table
<sub>Column name</sub>|<sub>Logical Type</sub>|<sub>Physical Type</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>description</sub>
---|---|---|---|---|---|
<sub>AdminMemberID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub></sub>|<sub>Admin ID</sub>
<sub>AdminMemberPWD</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>CloudBread v2 is using external authentication provider(Facebook, Twitter, Microsoft ID, Google ID). Hash encryption</sub>
<sub>AdminMemberEmail</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index, Unique</sub>|<sub></sub>|<sub>Email address</sub>
<sub>IDCreateAdminMember</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>ID Creator ID</sub>
<sub>AdminGroup</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Admin group : Admin, Operator, Reader</sub>
<sub>TimeZoneID</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub>Korea Standard Time</sub>|<sub>Member UTC convert purpose TimeZone.</sub>
<sub>PINumber</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>SSN PID</sub>
<sub>Name1</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Name 1</sub>
<sub>Name2</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Name 2</sub>
<sub>Name3</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Name 3</sub>
<sub>DOB</sub>|<sub>string</sub>|<sub>nvarchar(16)</sub>|<sub></sub>|<sub></sub>|<sub>YYYYMMDD</sub>
<sub>LastIPaddress</sub>|<sub>string</sub>|<sub>nvarchar(32)</sub>|<sub></sub>|<sub></sub>|<sub>Last login IP address</sub>
<sub>LastLoginDT</sub>|<sub>datetime</sub>|<sub>nvarchar(32)</sub>|<sub></sub>|<sub></sub>|<sub>Last login datetime</sub>
<sub>LastLogoutDT</sub>|<sub>datetime</sub>|<sub>nvarchar(32)</sub>|<sub></sub>|<sub></sub>|<sub>Last logout datetime</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>CreatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##MemberItemPruchase table
<sub>Column name</sub>|<sub>Logical Type</sub>|<sub>Physical SQL Type</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Description</sub>
---|---|---|---|---|---|
<sub>MemberItemPruchaseID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Prefer GUID</sub>
<sub>MemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Logical FK</sub>
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Logical FK</sub>
<sub>PurchasePrice</sub>|<sub>int64</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase price</sub>
<sub>PurchaseQuantity</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase quantity</sub>
<sub>PGinfo1</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Paygate info1</sub>
<sub>PGinfo2</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Paygate info2</sub>
<sub>PGinfo3</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Paygate info3</sub>
<sub>PGinfo4</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Paygate info4</sub>
<sub>PGinfo5</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Paygate info5</sub>
<sub>PurchaseDeviceID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Purchase device ID</sub>
<sub>PurchaseDeviceIPAddress</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>purchase device IP address</sub>
<sub>PurchaseDeviceMACAddress</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase device MAC address</sub>
<sub>PurchaseDT</sub>|<sub>datetime</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub>(sysutcdatetime())</sub>|<sub>Purchase datetime</sub>
<sub>PurchaseCancelYN</sub>|<sub>bool</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub>N</sub>|<sub>Purchase cancel flag</sub>
<sub>PurchaseCancelDT</sub>|<sub>datetime</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase cancel datetime</sub>
<sub>PurchaseCancelingStatus</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase cancel satus code 0 - OK(default) / 1 - return done  / 2  -user requested return / 3 - return process on going / you could set up your status code by yourself.</sub>
<sub>PurchaseCancelReturnedAmount</sub>|<sub>int64</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase cancel return price</sub>
<sub>PurchaseCancelDeviceID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Purchase cancel device ID</sub>
<sub>PurchaseCancelDeviceIPAddress</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase cancel device IP address</sub>
<sub>PurchaseCancelDeviceMACAddress</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub></sub>|<sub></sub>|<sub>Purchase cancel device MAC address</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>PurchaseCancelConfirmAdminMemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Purchase cancel approved admin member ID</sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##ItemList table
<sub>Column name</sub>|<sub>Logical Type</sub>|<sub>Physical Type</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Description</sub>
---|---|---|---|---|---|
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Item ID</sub>
<sub>ItemName</sub>|<sub>string</sub>|<sub>nvarchar(12)</sub>|<sub>NC Index, Unique</sub>|<sub></sub>|<sub>Item name</sub>
<sub>ItemDescription</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Item description</sub>
<sub>ItemPrice</sub>|<sub>int64</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item price</sub>
<sub>ItemSellPrice</sub>|<sub>int64</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item sell price</sub>
<sub>ItemCategory1</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Item category 1</sub>
<sub>ItemCategory2</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Item category 2</sub>
<sub>ItemCategory3</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Item category 3</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>IteamCreateAdminID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Item created admin member ID</sub>
<sub>IteamUpdateAdminID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Item last modified admin member ID</sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##MemberItems table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>MemberItemID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Member item ID</sub>
<sub>MemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Member ID - FK</sub>
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Item ID - FK</sub>
<sub>ItemCount</sub>|<sub>bigint</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Item count number</sub>
<sub>ItemStatus</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item stats (damaged or something - check multiple item YN)</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##MemberGameInfo table
<sub>Column name</sub>|<sub>logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>MemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>PK, NC Index</sub>|<sub></sub>|<sub>Member ID</sub>
<sub>Level</sub>|<sub>int</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Game level</sub>
<sub>Exps</sub>|<sub>int64</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Exp point. Level up measure point for level up, save at client side.(level2 = exp 300 / level3 - exp 500) Everytime getting exp point, compare level up measure point at client side.</sub>
<sub>Points</sub>|<sub>int64</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Game point data - used for leader board and redis rank service</sub>
<sub>UserSTAT1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 1</sub>
<sub>UserSTAT2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 2</sub>
<sub>UserSTAT3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 3</sub>
<sub>UserSTAT4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 4</sub>
<sub>UserSTAT5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 5</sub>
<sub>UserSTAT6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 6</sub>
<sub>UserSTAT7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 7</sub>
<sub>UserSTAT8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 8</sub>
<sub>UserSTAT8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 9</sub>
<sub>UserSTAT10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Save members various game status 10</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##MemberGameInfoStages table
<sub>Column name</sub>|<sub>logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>MemberGameInfoStageID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Member Stage ID</sub>
<sub>MemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Member ID - FK</sub>
<sub>StageName</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Stage Name</sub>
<sub>StageStatus</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Satge status. You can set this data by yourself to indentify the status.</sub>
<sub>Category1</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage category 1</sub>
<sub>Category2</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage category 2</sub>
<sub>Category3</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage category 3</sub>
<sub>Mission1</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage mession or mission result 1</sub>
<sub>Mission2</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage mession or mission result 2</sub>
<sub>Mission3</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage mession or mission result 3</sub>
<sub>Mission4</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage mession or mission result 4</sub>
<sub>Mission5</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Stage mession or mission result 5</sub>
<sub>Points</sub>|<sub>int</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Stage point</sub>
<sub>StageStat1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Stage status 1</sub>
<sub>StageStat2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Stage status 2</sub>
<sub>StageStat3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Stage status 3</sub>
<sub>StageStat4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Stage status 4</sub>
<sub>StageStat5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub>Stage status 5</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##GiftDepository table
<sub>Column name</sub>|<sub>logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Note</sub>
---|---|---|---|---|---|
<sub>GiftDepositoryID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Gift Depository ID</sub>
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Item ID - FK</sub>
<sub>ItemCount</sub>|<sub>bigint</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>item count number</sub>
<sub>FromMemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>From member ID - FK</sub>
<sub>ToMemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC Index</sub>|<sub></sub>|<sub>Send to member ID - FK</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>SentMemberYN</sub>|<sub>bool</sub>|<sub>nvarchar(40)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>Gift sented to friend YN flag</sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##Notices table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>NoticeID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Notice ID</sub>
<sub>NoticeCategory1</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Notice Category 1 - Popup notice, System maintenance notice, General notice and etc. - you can set it by yourself.</sub>
<sub>NoticeCategory2</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Notice Category 2</sub>
<sub>NoticeCategory3</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Notice Category 3</sub>
<sub>TargetGroup</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Admin created group for notice target</sub>
<sub>TargetOS</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Target OS. Android or iOS …</sub>
<sub>TargetDevice</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Target Device. Galaxy or …</sub>
<sub>NoticeImageLink</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Notice image link. Upload image on Blob strorage with Azure Storage Explorer and then set the link(optional use - CDN endpoint)</sub>
<sub>Title</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Notice title</sub>
<sub>Content</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Notice content and image links</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>NoticeDurationFrom</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>No encryption / Notice start datetime. It's used for where condition of procedure.</sub>
<sub>NoticeDurationTo</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>NE / Notice end datetime. It's used for where condition of procedure.</sub>
<sub>OrderNumber</sub>|<sub>int</sub>|<sub>int</sub>|<sub>NE</sub>|<sub>0</sub>|<sub>No encryption. Notice order number. Used by procedure order by clause.</sub>
<sub>CreateAdminID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC Index, NE</sub>|<sub></sub>|<sub>Create admin member ID</sub>
<sub>HideYN</sub>|<sub>Bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>Bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##GameEvents table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>GameEventID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Event ID</sub>
<sub>eventCategory1</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Event Category 1 - You can set by yourself.</sub>
<sub>eventCategory2</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Event Category 2</sub>
<sub>eventCategory3</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Event Category 3</sub>
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC index</sub>|<sub></sub>|<sub>item ID - FK</sub>
<sub>ItemListName</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Item came</sub>
<sub>ItemListDescription</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Item description</sub>
<sub>ItemCount</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item count number</sub>
<sub>ItemStatus</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item status</sub>
<sub>TargetGroup</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Target group made by admin member</sub>
<sub>TargetOS</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Target OS - iOS, Android…</sub>
<sub>TargetDevice</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Target device - Galaxy …</sub>
<sub>EventImageLink</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Event image link. Upload image on Blob strorage with Azure Storage Explorer and then set the link(optional use - CDN endpoint)</sub>
<sub>Title</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Event title</sub>
<sub>Content</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Event contents</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>CreateAdminID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Create admin member ID</sub>
<sub>HideYN</sub>|<sub>string</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>string</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>OrderNumber</sub>|<sub>string</sub>|<sub>int</sub>|<sub>NE</sub>|<sub>0</sub>|<sub>No encryption. Notice order number. Used by procedure order by clause.</sub>
<sub>EventDurationFrom</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC index - Between</sub>|<sub></sub>|<sub>No encryption - event start datetime</sub>
<sub>EventDurationTo</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC index - Between</sub>|<sub></sub>|<sub>No encryption - event end datetime</sub>
<sub>CreatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>C index</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##GameEvents table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>GameEventID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Event ID</sub>
<sub>eventCategory1</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Event Category 1 - You can set by yourself.</sub>
<sub>eventCategory2</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Event Category 2</sub>
<sub>eventCategory3</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Event Category 3</sub>
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC index</sub>|<sub></sub>|<sub>item ID - FK</sub>
<sub>ItemListName</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Item came</sub>
<sub>ItemListDescription</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Item description</sub>
<sub>ItemCount</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item count number</sub>
<sub>ItemStatus</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item status</sub>
<sub>TargetGroup</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Target group made by admin member</sub>
<sub>TargetOS</sub>|<sub>string</sub>|<sub>nvarchar(40)</sub>|<sub></sub>|<sub></sub>|<sub>Target OS - iOS, Android…</sub>
<sub>TargetDevice</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Target device - Galaxy …</sub>
<sub>EventImageLink</sub>|<sub>string</sub>|<sub>nvarchar(512)</sub>|<sub></sub>|<sub></sub>|<sub>Event image link. Upload image on Blob strorage with Azure Storage Explorer and then set the link(optional use - CDN endpoint)</sub>
<sub>Title</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Event title</sub>
<sub>Content</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Event contents</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>CreateAdminID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Create admin member ID</sub>
<sub>HideYN</sub>|<sub>string</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>string</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>OrderNumber</sub>|<sub>string</sub>|<sub>int</sub>|<sub>NE</sub>|<sub>0</sub>|<sub>No encryption. Notice order number. Used by procedure order by clause.</sub>
<sub>EventDurationFrom</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC index - Between</sub>|<sub></sub>|<sub>No encryption - event start datetime</sub>
<sub>EventDurationTo</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC index - Between</sub>|<sub></sub>|<sub>No encryption - event end datetime</sub>
<sub>CreatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub>C index</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetimeoffset(7)</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>string</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##Coupon table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>note</sub>
---|---|---|---|---|---|
<sub>CouponID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Coupon ID</sub>
<sub>CouponCategory1</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Coupon Category 1 - You can set by yourself.</sub>
<sub>CouponCategory2</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Coupon Category 2</sub>
<sub>CouponCategory3</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Coupon Category 3</sub>
<sub>ItemListID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC index</sub>|<sub></sub>|<sub>Item ID - FK</sub>
<sub>ItemCount</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item count number</sub>
<sub>ItemStatus</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Item status</sub>
<sub>TargetGroup</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Admin create target group</sub>
<sub>TargetOS</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Target OS - Android, iOS…</sub>
<sub>TargetDevice</sub>|<sub>string</sub>|<sub>nvarchar(80)</sub>|<sub></sub>|<sub></sub>|<sub>Target device - Galaxy …</sub>
<sub>Title</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>Coupon title</sub>
<sub>Content</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Coupon content</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(max)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>CouponDurationFrom</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC Index, NE - Between</sub>|<sub></sub>|<sub>No encryption - coupon start datetime</sub>
<sub>CouponDurationTo</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC Index, NE - Between</sub>|<sub></sub>|<sub>No encryption - coupon end datetime</sub>
<sub>OrderNumber</sub>|<sub>int</sub>|<sub>int</sub>|<sub>NE</sub>|<sub>0</sub>|<sub>No encryption. Notice order number. Used by procedure order by clause.</sub>
<sub>DupeYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>No Encryption. Not just for one member but also, resusable for everone.  Duplication YN flag. For the onetime usage, set it N or multiple use by other member set it Y</sub>
<sub>CreateAdminID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NE</sub>|<sub></sub>|<sub>Create admin ID</sub>
<sub>HideYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>bool</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##CouponMember table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Note</sub>
---|---|---|---|---|---|
<sub>CouponMemberID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Coupon meber ID</sub>
<sub>CouponID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>NC index</sub>|<sub></sub>|<sub>Coupon ID - FK</sub>
<sub>MemberID</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>NC index</sub>|<sub></sub>|<sub>Member ID - FK</sub>
<sub>sCol1</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub>string</sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>HideYN</sub>|<sub>string</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub>string</sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##MemberAccountBlockLog table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Note</sub>
---|---|---|---|---|---|
<sub>MemberAccountBlockID</sub>|<sub></sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Member account block ID</sub>
<sub>MemberID</sub>|<sub></sub>|<sub>nvarchar(256)</sub>|<sub>NC index</sub>|<sub></sub>|<sub>Member ID - FK</sub>
<sub>MemberAccountBlockReasonCategory1</sub>|<sub></sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Block reason 1 - abusing or insulting ..</sub>
<sub>MemberAccountBlockReasonCategory2</sub>|<sub></sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Block reason 2</sub>
<sub>MemberAccountBlockReasonCategory3</sub>|<sub></sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Block reason 3</sub>
<sub>MemberAccountBlockReason </sub>|<sub></sub>|<sub>nvarchar(1000)</sub>|<sub></sub>|<sub></sub>|<sub>Account block reason</sub>
<sub>MemberAccountBlockProcess</sub>|<sub></sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Accunt block process - starting block, block released, un block …</sub>
<sub>sCol1</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol2</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol3</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol4</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol5</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol6</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol7</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol8</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol9</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>sCol10</sub>|<sub></sub>|<sub>nvarchar(MAX)</sub>|<sub></sub>|<sub></sub>|<sub></sub>
<sub>CreateAdminID</sub>|<sub></sub>|<sub>nvarchar(128)</sub>|<sub>NC index, NE</sub>|<sub></sub>|<sub>Create admin member ID</sub>
<sub>HideYN</sub>|<sub></sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>HideYN</sub>
<sub>DeleteYN</sub>|<sub></sub>|<sub>nvarchar(1)</sub>|<sub>NE</sub>|<sub>N</sub>|<sub>DeleteYN</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>c index, NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NE</sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##ServerInfo table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Note</sub>
---|---|---|---|---|---|
<sub>InfoID</sub>|<sub>string</sub>|<sub>nvarchar(128)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Server info ID</sub>
<sub>ServerLists</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub></sub>|<sub></sub>|<sub>Use for multiple server cluster service</sub>
<sub>Version</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub></sub>|<sub></sub>|<sub>Version info setting for your game</sub>
<sub>ResourceLink</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>Resource or asset download links. Split the files resource file list and utilize Azure CDN.</sub>
<sub>EULAText</sub>|<sub>string</sub>|<sub>nvarchar(8000)</sub>|<sub></sub>|<sub></sub>|<sub>EULA text usage</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>C Index</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>
<sub>DataFromRegion</sub>|<sub>string</sub>|<sub>nvarchar(64)</sub>|<sub></sub>|<sub></sub>|<sub>DataFromRegion</sub>
<sub>DataFromRegionDT</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub></sub>|<sub>DataFromRegionDT</sub>

##StatData table
<sub>Column name</sub>|<sub>Logical</sub>|<sub>Physical</sub>|<sub>PK, Index, Constraint</sub>|<sub>Default Value</sub>|<sub>Note</sub>
---|---|---|---|---|---|
<sub>StatID</sub>|<sub>string</sub>|<sub>nvarchar(50)</sub>|<sub>PK, NC Index</sub>|<sub>(newid())</sub>|<sub>Statistics ID</sub>
<sub>CategoryName</sub>|<sub>string</sub>|<sub>nvarchar(256)</sub>|<sub>C Index</sub>|<sub></sub>|<sub>Statistics group name</sub>
<sub>CountNum</sub>|<sub>int</sub>|<sub>bigint</sub>|<sub></sub>|<sub></sub>|<sub>number data</sub>
<sub>Fields</sub>|<sub>string</sub>|<sub>nvarchar(4000)</sub>|<sub></sub>|<sub></sub>|<sub>field name</sub>
<sub>Groups</sub>|<sub>string</sub>|<sub>nvarchar(100)</sub>|<sub></sub>|<sub></sub>|<sub>cohort group name</sub>
<sub>CreatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub>NC Index</sub>|<sub>(sysutcdatetime())</sub>|<sub>CreatedAt</sub>
<sub>UpdatedAt</sub>|<sub>datetime</sub>|<sub>datetimeoffset(7)</sub>|<sub></sub>|<sub>(sysutcdatetime())</sub>|<sub>UpdatedAt</sub>