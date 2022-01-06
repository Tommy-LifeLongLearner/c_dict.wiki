## STF_DICT * STF_DICT_CREATE()
**Action:** Create a new dictionary
**Return:** The address of the new dictionary
**Arguments:** None

## STF_DICT_ADD(dict, key, value)
**Action:** Add a key value pair to a dictionary
**Return:** [bool] Whether the operation has succeded
**Arguments:** 
* dict => [dict] A dictionary to add the key value pair in 
* key => [char *] The key to add 
* value => [any supported type] The value of the key 

## STF_DICT_UPDATE(dict, key, value)
**Action:** Update the value of a key
**Return:** [bool] Whether the operation has succeded
**Arguments:**  
* dict => [dict] A dictionary to update the key's value in 
* key => [char *] The key to update its value 
* value => [any supported type] The new value of the key 

## void * STF_DICT_GET(STF_DICT *dict, char *key)
**Action:** Get the value of a key
**Return:** [void *] A void pointer of the value or `NULL` if the key doesn't exist
**Arguments:**
* dict => [dict] A dictionary to get the key's value from 
* key => [char *] The key to get  

## bool STF_DICT_INCLUDES(STF_DICT *dict, char *key)
**Action:** Check whether a dictionary includes a key
**Return:** [bool] whether a dictionary includes a key
**Arguments:**
* dict => [dict] A dictionary to search in 
* key => [char *] The key to search for

## void STF_DICT_PRINT(STF_DICT *dict)
**Action:** Print a dictionary
**Return:** None
**Arguments:**
* dict => [dict] A dictionary to print

## void STF_DICT_PRINTD(STF_DICT *dict)
**Action:** Print a dictionary and the type of each key's value for debugging
**Return:** None
**Arguments:**
* dict => [dict] A dictionary to print

## void * STF_DICT_FOREACH(STF_DICT *dict, void * (*callback)(STF_DICT_ITEM *currentItem, int index))
**Action:** Call a callback function on each dictionary item
**Return:** [void *] `NULL` by default unless the callback function explicitly returns something
**Arguments:** 
* dict => [dict] A dictionary to loop in and call that function on its items
* callback => [function] The callback function to execute on each item given two args
the current item [STF_DICT_ITEM] and the index of that item [int] and returns a void pointer [void *]

## STF_DICT * STF_DICT_COPY(STF_DICT *dict)
**Action:** Create a deep copy of a dictionary
**Return:** [dict] A new copy of the given dict
**Arguments:**
* dict => [dict] A dict to copy

## bool STF_DICT_REMOVE(STF_DICT *dict, char *key)
**Action:** Remove a key value pair from a dictionary
**Return:** [bool] Whether the operation has succeded 
**Arguments:**
* dict => [dict] A dictionary to remove from 
* key => [char *] The key to remove

## void STF_DICT_CLEAR(STF_DICT *dict)
**Action:** Clear a dictionary (Make it empty)
**Return:** None
**Arguments:**  
* dict => [dict] A dictionary to clear

## STF_DELETE_DICT(dict)
**Action:** Delete a dictionary (clear the dictionary and make it points to NULL)
**Return:** None
**Arguments:** 
* dict => [dict] A dictionary to delete