Mysql database
# Tables
## Users
|        Users     |         |
| ------------- | -------------        |
| email          | string |
| password           | string |

## Suppliers
|        Suppliers     |         |
| ------------- | -------------        |
| email          | string |
| phone           | string |
| address           | string |
| field           | string |



## Products
|        Products     |         |
| ------------- | -------------        |
| name          | string |
| description           | string |
| quantity           | integer |
| price           | decimal |
| status           | integer |
| supplier_id           | bigInt - foreign key |


