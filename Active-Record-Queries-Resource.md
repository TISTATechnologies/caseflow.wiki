Here is a consolidated guide resource for Active Record Queries

## **Rails Console**
UAT
```
ssm certification uat auto
sudo su -c "source /opt/caseflow-certification/caseflow-certification_env.sh; cd /opt/caseflow-certification/src; bin/rails c"
```

Prod
```
ssm certification prod auto
sudo su -c "source /opt/caseflow-certification/caseflow-certification_env.sh; cd /opt/caseflow-certification/src; bin/rails c"
```


***


## **Appeals**
### **View appeal tree**
<details> <summary>Code snippet</summary>

```ruby
RequestStore[:current_user] = User.system_user
uuid  = "" # Add uuid here
appeal = Appeal.find_by(uuid: uuid)
appeal.treee # Prints out appeal tree
```
</details>

## **Factories**
### **Invoking a factory locally**
<details> <summary>Code snippet</summary>

```ruby
FactoryBot.create(:NAME_OF_FACTORY)
#example 
FactoryBot.create(:bgs_attorney)
```
</details>


## **Intake Queries**

See [Intake Bat Team Training](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Batteam-Training#upstream-errors)
