## [Lists:]()
### [LIST_CREATE()]()
**Action:** Create a new List \
**Return:** The address of the new List \
**Arguments:** None

### [LIST_ADD(LIST, value)]()
**Return:** [bool]() Whether the operation has succeded \
**Arguments:**
* LIST => [LIST]() A List to add the item in
* value => [any supported type] The value of the item

### [LIST_UPDATE(LIST, index, value)]()
**Action:** Update the value of the item at the index \
**Return:** [bool]() Whether the operation has succeded \
**Arguments:**
* LIST => [LIST]() A List to update the item's value in
* index => [int]() The index of the item to update its value
* value => [any supported type] The new value of the item 

### [LIST_GET(LIST, index)]()
**Action:** Get the value of the item at the index \
**Return:** [void *]() A void pointer of the value or `NULL` if the item doesn't exist \
**Arguments:**
* LIST => [LIST]() A List to get the item's value from
* index => [int]() The index of the item to get

### [LIST_INCLUDES(LIST, value)]()
**Action:** Check whether a List includes a value \
**Return:** [bool]() Whether a List includes a value \
**Arguments:**
* LIST => [LIST]() A List to search in 
* value => [value]() The item to search for

### [LIST_PRINT(LIST)]()
**Action:** Print a List \
**Return:** None \
**Arguments:**
* LIST => [LIST]() A List to print

### [LIST_PRINTD(LIST)]()
**Action:** Print a List and the type of each item's value for debugging \
**Return:** None \
**Arguments:**
* LIST => [LIST]() A List to print

### [LIST_FOREACH(LIST, callback(currentItem, int))]()
**Action:** Call a callback function on each List item \
**Return:** [void *]() `NULL` by default unless the callback function explicitly returns something \
**Arguments:** 
* LIST => [LIST]() A List to loop in and call that function on its items
* callback => [function]() The callback function to execute on each item given two args
the current item [LIST_ITEM]() and the index of that item [int]() and returns a void pointer [void *]()

### [LIST_COPY(LIST)]()
**Action:** Create a deep copy of a List \
**Return:** [LIST]() A new copy of the given LIST \
**Arguments:**
* LIST => [LIST]() A LIST to copy

### [LIST_REMOVE(LIST, index)]()
**Action:** Remove an item from a List \
**Return:** [bool]() Whether the operation has succeded \
**Arguments:**
* LIST => [LIST]() A List to remove from 
* index => [int]() The index of the item to remove

### [LIST_CLEAR(LIST)]()
**Action:** Clear a List (Make it empty) \
**Return:** None \
**Arguments:**  
* LIST => [LIST]() A List to clear

### [LIST_DELETE(LIST)]()
**Action:** Delete a List (clear the List and make it points to `NULL`) \
**Return:** None \
**Arguments:** 
* LIST => [LIST]() A List to delete
