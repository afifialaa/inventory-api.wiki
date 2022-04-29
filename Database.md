Mysql database
# Schema
![inventory_erd](https://user-images.githubusercontent.com/36817080/166000284-fdafad40-19ed-408c-93f6-6c96bf5655bc.png)

# Tables
## User
|        User    |         |
| ------------- | -------------        |
| email          | string |
| password           | string |

## Supplier
|        Supplier    |         |
| ------------- | -------------        |
| email          | string |
| phone           | string |
| address           | string |
| field           | string |



## Product
|        Product   |         |
| ------------- | -------------        |
| name          | string |
| description           | string |
| quantity           | integer |
| price           | decimal |
| status           | integer |
| supplier_id           | bigInt - foreign key |


