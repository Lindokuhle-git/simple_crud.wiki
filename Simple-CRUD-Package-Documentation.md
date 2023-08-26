# Simple CRUD Package Documentation
***


**The simple_crud package provides a set of utility functions to simplify working with SQLite databases by offering basic CRUD (Create, Read, Update, Delete) operations. This package aims to abstract away the complexities of writing SQL statements, allowing developers to manipulate data without directly writing SQL queries.**

### Installation


### Usage

**Initialization**

Before using any functions from the simple_crud package, you need to set the configuration of the database using the set_CONFIG_DB_NAME function. This configuration specifies the database file name:

<img width="487" alt="image" src="https://github.com/Lindokuhle-git/simple_crud/assets/80815469/c8987b7e-5b0a-4c1c-b76f-f2f18e602f2b">

***


**Creating a Table**

To create a new table in the database, you can use the create_table function. Provide the table name and a list of column definitions as tuples:

<img width="486" alt="image" src="https://github.com/Lindokuhle-git/simple_crud/assets/80815469/3f03672b-d5c1-49c0-b3db-ae8bc9e70e81">

***


**Reading Data**

You can read data from a table using the read_table function. Provide the table name, and the function returns a list of records from the table:

<img width="482" alt="image" src="https://github.com/Lindokuhle-git/simple_crud/assets/80815469/ab7551af-c69c-49c0-b657-0bcce30b6597">

***

**Updating Data**

To update records in a table based on a given condition, use the update_table function. Provide the table name, a dictionary of column-value pairs to update, and a dictionary of column-value pairs to define the condition:

<img width="487" alt="image" src="https://github.com/Lindokuhle-git/simple_crud/assets/80815469/66e4d425-3f9a-4f6d-93ce-8369a6c9264c">

***

**Deleting data from table**

You can delete records from a table using the delete_table function. Provide the table name to define the condition for deletion:

<img width="484" alt="image" src="https://github.com/Lindokuhle-git/simple_crud/assets/80815469/608e2570-54f7-4378-806d-a99bae713f32">

***


### Contributing

Contributions are not allowed as of current.

### License

The simple_crud package is distributed under the MIT License. See the [LICENSE](https://github.com/your_username/simple_crud/blob/main/LICENSE) file for more details.

### Contact

For any questions or feedback, you can contact us at [support@simple-crud-package.com](lindokuhlerajuili@gmail.com).
