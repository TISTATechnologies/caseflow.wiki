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

### **Post-decision motions**

All vacate streams for an appeal have the same docket number. Therefore, to find the post-decision motions related to that docket number:

<details><summary>Code snippet</summary>

```ruby
appeal = Appeal.find_by_uuid(uuid)
PostDecisionMotion.where(appeal: Appeal.where(stream_docket_number: appeal.docket_number).all)
```
</details>

Alternatively, if you know you have the original appeal and specifically want post-decision motions started from that appeal:

<details><summary>Code snippet</summary>

```ruby
appeal = Appeal.find_by_uuid(uuid)
PostDecisionMotion.where(task: appeal.tasks)
```
</details>

## **Legacy appeals**
### **Searching VACOLS by docket number**
<details> <summary>Code snippet</summary>

```ruby
cases = VACOLS::Case.joins(:folder).where("folder.tinum": docket_number)
vacols_ids = cases.map(&:id)
legacy_appeals = LegacyAppeal.where(vacols_id: vacols_ids)
```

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
