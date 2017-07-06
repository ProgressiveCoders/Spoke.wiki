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