# How to add your own module to carpe

### 1. Add your own module in 'modules' directory.

Return value of module should be list.

### 2. Add xxx_connector.py in 'modules' directory.

There are many connectors in carpe that you can refer!

### 3. Add yaml file in 'modules/schema' directory.
You should add your module name, description, db table name, column name, and type.

### 4. Add import to '__init__.py' in 'modules' directory.
ex) from modules import xxx_connector