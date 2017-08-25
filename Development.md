This API is based on [Flask](http://flask.pocoo.org/) for web API and [Marshmallow](http://marshmallow.readthedocs.io/en/latest/) for object serialization. It uses [SQLite](https://www.sqlite.org/) as database engine and [SQLAlchemy](https://www.sqlalchemy.org/) as SQL toolkit.  

4 objects co-exists : 

* Models: linked to a wrapper file

* Nodes: implementing models

* Attributes: connected to a specific node

* Links: between attributes

The data structure is not yet fixed and will be modified to match Simulation Package for the 3DCityDB.