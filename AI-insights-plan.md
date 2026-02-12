# AI insights planned design document

## High Level Design

- Average values of paramters of activities categorised based on effort and other factors will be saved in database specific to user, activity type and activity category
- When an activity is added, delta to existing average is calculated as saved
- Based on this delta values, an llm of choice will create readable insights (For now only supporting openai, you can set OPENAI_API_KEY in env)

## Rules

- To categorise activities into different categories such as recovery, easy and more, few rules will be set in place
- For example, distance, HR intensity, elevation gain and loss
- Values for these parameters are set by default, you can change this values in the utils file in user_category_rules for server before running the migrations (else change in database), or user specfic in database for now.
- Infuture changes will be made in UI to user can see and change the rules specfic to them.
- So based on the set values activities will be separated into different efforts.

## New activity flow

- When new activity is added, based on existing rules, activity will be assigned a category
- A delta of parameter values is calculated with existing average values for matching category and saved in database
- These delta values will be sent to an llm along with structure and few examples (few shot prompting) to create user readable insights
- If required you can change the format and example or the entire prompt in activity_ai_insights.utils
- Average is updated by taking new activity values (existing + new_activity_value / sum + 1)
- In future if ever new insights are to be created, it will be based on delta values calculated at the activity creation

## When activity is deleted

- When an activity is deleted, the averages are updated according to it.
- existing - activity_value / sum - 1

## New user flow

- When new user is created default rules will be added for the new user.
- The default values will be picked up from activity types utils dynamicaly
- Same function is being for intial [migrations](#migrations) as well

## Insights for older activities

- A function is being developed which will create insights for older activies in order
- How and where to put place the option to show is yet to be decided

## Database tables design

- **OUTDATED**

![DB Design](images/ai_insgihts_db_design.png)

## Migrations

- Few set of data insert migraions are added for this feature
- Migration to insert activity types, orginally they are only maintained in the utils, still mainted in the utils but the migration will pick up the utils file and dynamically insert types into the table
- If ever new activity type is added after new migration, it need to be added into the database manually
- Same logic with activity categories and default rules, they are mainted in the utils to maintain uniformity in the design, so if changes are made to either of these, a manual change need to be made in the database
- If things were just added, make executed in migration_satata table false and restart server, default migrations will take values from utils and will add new ones (it wont delete things, if edits were made, it will simply add new ones)

## Todo
- Add option to enable and disable AI insights
- Add support for multiple vendors and local LLMS
- **Unit tests**
- Insights for older activies, place the option somewhere in the UI
- UI for user to be able to change default values for the rules for each activity

## Future plans

- Use time series to predict future times (may be 🤷‍♂️🤷‍♂️🤷‍♂️🤷‍♂️)
