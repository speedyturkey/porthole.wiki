Porthole makes a couple of assumptions about your project structure.

Below is an example of a basic project structure where `report1.py` and `report2.py` are reporting scripts that utilize Porthole.

```
|-- Project
  |-- config
    |-- config.ini
  |-- queries
    |-- query1.sql
    |-- query2.sql
  report1.py
  report2.py
```

You need to define a `config/config.ini` file, containing information related to your database connections and other resources (see [here](Configuration) for more information). You also need to define a directory which will hold any SQL queries that will be a part of your project. As shown above, by default this directory is called `queries`.