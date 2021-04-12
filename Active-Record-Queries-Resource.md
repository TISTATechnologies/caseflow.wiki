Here is a consolidated guide resource for Active Record Queries

## **Appeals**
1. View appeal tree
```
RequestStore[:current_user] = User.system_user
uuid  = "" # Add uuid here
appeal = Appeal.find_by(uuid: uuid)
appeal.treee # Prints out appeal tree
```