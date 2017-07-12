[Simple SQL queries and their RethinkDB equivs](https://rethinkdb.com/docs/sql-to-reql/python/)
[Cookbook-style reference for more specific queries](https://rethinkdb.com/docs/cookbook/javascript/)

Example query translations:

SQL

`SELECT title, answer_options, question, script from interaction_step join campaign on interaction_step.campaign_id = campaign.id where title = 'Cats';`

ReQL (in Data Explorer)

`r.db('spokedev').table('interaction_step').innerJoin(r.db('spokedev').table('campaign'),function(interaction_step, campaign){return interaction_step["campaign_id"]==campaign["id"]}).pluck({"right":"title", "left": ["answer_options","question","script"]}).filter({"right": {"title":"Cats"}}).zip()`

SQL

`SELECT interaction_step.* from interaction_step join campaign on interaction_step.campaign_id = campaign.id where title = 'Cats';`

ReQL (Data Explorer)

`r.db('spokedev').table('interaction_step').innerJoin(r.db('spokedev').table('campaign'),function(interaction_step, campaign){return interaction_step["campaign_id"]==campaign["id"]}).filter({"right": {"title":"Cats"}}).pluck("left")`

There are several slightly different ReQL syntaxes for different programming languages - so anything you find by Googling may be slightly off. E.g. `inner_join` might convert to `innerJoin` depending on the context and language.

## Complex examples

### concatMap (data explorer)

QUERY:
`r.db('spokedev').table('question_response').getAll('917987c3-929c-4c01-9fcd-61fbf1885edd', { index: 'campaign_contact_id'}).eqJoin('interaction_step_id', r.db('spokedev').table('interaction_step'))`

RESULT:

    {
        "left": {
            "campaign_contact_id":  "917987c3-929c-4c01-9fcd-61fbf1885edd" ,
            "created_at": Tue Jul 11 2017 17:19:17 GMT+00:00 ,
            "id":  "dbbe24e0-d230-43e9-b263-6002c34d0192" ,
            "interaction_step_id":  "447570be-7984-5cc6-9e96-943c9fece330" ,
            "value":  "Well"
        } ,
        "right": {
            "answer_option":  "" ,
            "answer_options": [
                {
                "interaction_step_id":  "f4fd1978-2ad2-55a4-a8b3-f512b6b1cf7c" ,
                "value":  "Well"
                } ,
                {
                "interaction_step_id":  "d245e461-d022-56df-bc8d-47b24254f077" ,
                "value":  "Poorly"
                }
            ] ,
            "campaign_id":  "8c429f5b-2627-47b4-9395-5814a27e403f" ,
            "created_at": Tue Jul 11 2017 17:18:06 GMT+00:00 ,
            "id":  "447570be-7984-5cc6-9e96-943c9fece330" ,
            "parent_interaction_id":  "" ,
            "question":  "How are you doing today?" ,
            "script":  ""
        }
    }
    {
        "left": {
            "campaign_contact_id":  "917987c3-929c-4c01-9fcd-61fbf1885edd" ,
            "created_at": Tue Jul 11 2017 17:19:17 GMT+00:00 ,
            "id":  "48b2de5b-a4e1-4717-b481-389b3f64ed22" ,
            "interaction_step_id":  "f4fd1978-2ad2-55a4-a8b3-f512b6b1cf7c" ,
            "value":  "Yes"
        } ,
        "right": {
            "answer_option":  "Well" ,
            "answer_options": [
                {
                "interaction_step_id":  "1f3b68c2-54c0-5961-b4a3-3cff8632a777" ,
                "value":  "No"
                } ,
                {
                "interaction_step_id":  "58d3db41-8571-548d-87dd-905a54a17090" ,
                "value":  "Yes"
                }
            ] ,
            "campaign_id":  "8c429f5b-2627-47b4-9395-5814a27e403f" ,
            "created_at": Tue Jul 11 2017 17:18:06 GMT+00:00 ,
            "id":  "f4fd1978-2ad2-55a4-a8b3-f512b6b1cf7c" ,
            "parent_interaction_id":  "447570be-7984-5cc6-9e96-943c9fece330" ,
            "question":  "Would you feed the cat?" ,
            "script":  "Good!"
        }
    }

QUERY:
`r.db('spokedev').table('question_response').getAll('917987c3-929c-4c01-9fcd-61fbf1885edd', { index: 'campaign_contact_id'}).eqJoin('interaction_step_id', r.db('spokedev').table('interaction_step')).concatMap(function(row) {return row('right')('answer_options')})`

RESULT:

    {
    "interaction_step_id":  "f4fd1978-2ad2-55a4-a8b3-f512b6b1cf7c" ,
    "value":  "Well"
    } {
    "interaction_step_id":  "d245e461-d022-56df-bc8d-47b24254f077" ,
    "value":  "Poorly"
    } {
    "interaction_step_id":  "1f3b68c2-54c0-5961-b4a3-3cff8632a777" ,
    "value":  "No"
    } {
    "interaction_step_id":  "58d3db41-8571-548d-87dd-905a54a17090" ,
    "value":  "Yes"
    }