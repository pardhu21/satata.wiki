# AI insights planned design document

## Design

- Average value of activities separated based on effort and other factors will be saved in database
- When each activity is added, delta to existing average is calculated as saved
- Based on this delta values, an llm of choice will create readable insights

## Rules

- To separate activities, few rules will be set in place
- For example, distance, HR intensity, elevation gain and loss
- Values for these parameters will be set by default but user/admin can change these rules for the server/admin specific (yet to decide to keep to user specific or not)
- So based on the set values activities will be separated into different efforts

## New activity flow

- When new activity is added, based on existing rules activity will be assigned a category
- A delta of parameter values is calculated with existing average values for similar category and saved in database
- These delta values will be sent to an llm to create user readable insights
- Average of updated by taking new activities (existing + new_activity_value / sum + 1)
- In future if ever new insights are to be created, it will be based on delta values calculated at the activity creation

## Database tables design

![DB Design](images/ai_insgihts_db_design.png)

## Insights for older activities

- No plan at present

## Future plans

- Use time series to predict future times (may be 🤷‍♂️🤷‍♂️🤷‍♂️🤷‍♂️)
