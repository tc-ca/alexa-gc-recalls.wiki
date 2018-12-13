Here are some commands to keep your local development in sync with Alexa Skill Console and AWS Lambda:

* **Update local “skill.json” file**

 `ask api get-skill --skill-id --stage development > skill.json`

* **Update local models**

 `ask api get-model --skill-id <skill_id> --locale en-US --stage development > models/en-US.json`

* **Update deployed skill info**

 `ask api update-skill --skill-id <skill_id> --file skill.json --stage development --profile alexa-user`

* **Update deployed interaction model**

 `ask api update-model --skill-id <skill_id> --file models/en-US.json --locale en-Us --profile alexa-user --stage development`

* **Deploy Lambda function**

 `ask deploy -t lambda --profile alexa-user`
