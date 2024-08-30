Welcome to the digitized-recipe-format wiki!

The digitized recipe format is a TOML-based open standard for encoding recipes, their ingredients, and more. The format is intended for use by logistical calculation programs. 

The primary purposes of this standard are encoding recipes as a machine readable list of ingredients, and encoding ingredients with a set of properties, both to allow convenient calculation of supply logistics.

Recipes are a list of ingredients and their quantities. Optionally, they can have a related markdown document with human readable preparation instructions. 

Ingredients are where most of the information is contained. Ingredients consist of a name, some booleans that track diet incompatibilities (allergies, religious, etc), which units should be used for measurement, and price of purchase. 

TODO: Create and link specification overview page 

TODO: Create and link detailed specification explanations

## Project Scope
### Things we will be doing
A secondary feature (currently in the planning stage) is encoding the aspects of a person relevant to kitchen logistical planning: Their diet incompatibilities and approximate food intake. This will allow logistical programs to decide whether a certain recipe or set of recipes can satisfy a given group of people's needs. 

We will eventually specify type checking and formatting standards that programs parsing this format should adhere to. This will include checking that the date is an ISO 8601 calendar date, checking that numerical fields contain only numbers, and that text fields do not contain unprintable characters. 

### Things we might do
- At present, use of multiple currency formats is not supported. We may support this in the future if there is demand for it.
- Developer time permitting, we would like to write a parsing library for this format. For now, developers should use a TOML parser. 

### Things we will not be doing 
- Recipes in this format do not contain machine readable preparation instructions. There is an `instructions` field to specify a related markdown document with human-readable instructions. 



