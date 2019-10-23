Welcome to the cute wiki!

# current state
## can

TABL can be edited 

field layout can be defined

data can be saved

## cannot

not possible to edit VIEW 

no check for duplicate keys

# Log

## 24.10.2019

### source type information
gather some information on TABL and VIEW

some refactoring on source information to have one interface for "type" and then for TABL and VIEW one implementation for each.

### technical definition

added table ZCUTE_TECH to define table specific settings:
- authority for user group 
- authority for own maintenance group
- information that this table can be edited with CUTE

### field layout

Added table ZCUTE_FIELD so that the user can define specific settings for each field
- display as checkbox
- display as listbox
  - with key only
  - with text only
  - with bot key + text
- as icon
