# FeatureToggle

[FeatureToggle](https://github.com/department-of-veterans-affairs/caseflow-commons/blob/master/app/services/feature_toggle.rb) allows us to hide features behind a flag. Using this we can safely release partial features, hold back new UI until users have been prepared, and selectively activate features for testing with specific users.

## Usage on the back end

### Global
 
 `FeatureToggle.enable!(:foo)`

### Regional Office Specific
 
 `FeatureToggle.enable!(:bar, regional_offices: ["RO01", "RO02"])`

### User Specific 
 
 `FeatureToggle.disable!(:bar, users: ["CSS_ID_1", "CSS_ID_2"])`

## Meta
### Development Environment
Set all FeatureFlags to active in dev

`scripts/enable_features_dev.rb`

(*NOTE* this is run automatically as part of `make reset`.)

Individual global features can be adjusted on the [user selection page](http://localhost:3000/test/users) 

### Getting a FeatureFlag State

   `FeatureToggle.details_for(:foo)`

 - You must specify the scope at which you're checking the feature
   state: if you check `enabled?` without specifying a user, the result
   will be `false` if the feature is only enabled for specific
   user/regional office.
   
 `FeatureToggle.enabled?(:bar, user: current_user)`
   
 **NB:** State checking methods receive `User` objects, not Arrays

### Getting the current FeatureFlags
 
 `FeatureToggle.features`
 
 ```
 => [:appeals_status, :certification_v2, :reader]
 ```

## Usage on the front end

In many parts of the caseflow application, we use the following pattern to pass feature flags to and check if they are enabled on the front end.

`FeatureToggle`s are passed to a specific application through its [index.html.erb](https://github.com/department-of-veterans-affairs/caseflow/blob/79cf7a4a613fb61b6ccf4ee6360f854f5b6b57a6/app/views/reader/appeal/index.html.erb#L8-L10) file. This gives us the ability to [check these feature toggles](https://github.com/department-of-veterans-affairs/caseflow/blob/fa141c1cb21f27fd6f0049cc50f9fd57d4f98377/client/app/reader/PdfSidebar.jsx#L174) in specific components.