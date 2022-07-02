# Schema

### Products

| Column name         	| Data Type       	| Details                 	|
|---------------------	|-----------------	|-------------------------	|
| ID                  	| integer         	| null:false            	|
| title               	| string          	| null:false              	|
| description         	| string          	| null:false              	|
| Details Description 	| text            	|                         	|
| price               	| integer / float 	| null:false              	|
| categories          	| text            	| array:true, default:[]  	|
| created at          	| datetime        	| null:false              	|
| updated at          	| datetime        	| null:false              	|
| In Stock            	| boolean         	| null:false              	|


### Shopping Cart
| Column name 	| Data Type 	| Details    	|
|-------------	|-----------	|------------	|
| ID          	| integer   	| null:false 	|
| product ID  	| integer   	| null:false 	|
| quantity    	| integer   	| null:false 	|
| user ID     	| integer   	| null:false 	|
| created at  	| datetime  	| null:false 	|
| updated at  	| datetime  	| null:false 	|



### Users

| Column name              	| Data Type 	| Details                 	|
|--------------------------	|-----------	|-------------------------	|
| ID                       	| integer   	| null:false              	|
| username                 	| string    	| null:false, unique:true 	|
| Account_Fname            	| string    	|  null:false             	|
| account_Lname            	| string    	| null:false              	|
| email                    	| string    	| null:false              	|
| password/password digest 	| string    	| null:fasle              	|
| session token            	| string    	| null:false              	|
| created at               	| datetime  	| null:false              	|
| updated at               	| datetime  	| null:false              	|

### Reviews

| Column name                     	| Data Type 	| Details    	|
|---------------------------------	|-----------	|------------	|
| ID                              	| integer   	| null:false 	|
| user_id                         	| integer   	| null:false 	|
| product ID                      	| integer   	| null:false 	|
| review header                   	| string    	| null:false 	|
| reviewed by: (Aname / username) 	| string    	| null:fale  	|
| rating                          	| integer   	| null:false 	|
| review body                     	| text      	| null:false 	|
| verified purchase               	| boolean   	| null:false 	|
| created at                      	| datetime  	| null:false 	|
| updated at                      	| datetime  	| null:false 	|


### Bonus : Transaction History

| Column name      	| Data Type 	| Details    	|
|------------------	|-----------	|------------	|
| ID               	| integer   	| null:false 	|
| shopping cart ID 	| integer   	| null:false 	|
| user Id          	| integer   	| null:false 	|
| product ID       	| integer   	| null:false 	|
| Rating Filter    	| integer   	| ????       	|
| saved for later  	| integer   	| ????       	|
| created at            | datetime  	| null:false 	|
| updated at            | datetime  	| null:false 	|

### Bonus: Saved for later
| Column name 	| Data Type 	| Details    	|
|-------------	|-----------	|------------	|
| ID          	| integer   	| null:false 	|
| purchased   	| boolean   	| null:false 	|
| user Id     	| integer   	| null:false 	|
| product ID  	| integer   	| null:false 	|
| created at  	| datetime  	| null:false 	|
| updated at  	| datetime  	| null:false 	|

