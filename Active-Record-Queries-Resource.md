Here is a consolidated guide resource for Active Record Queries

## **Appeals**
### **View appeal tree**
<details> <summary>Code snippet</summary>

```ruby
RequestStore[:current_user] = User.system_user
uuid  = "" # Add uuid here
appeal = Appeal.find_by(uuid: uuid)
appeal.treee # Prints out appeal tree
```