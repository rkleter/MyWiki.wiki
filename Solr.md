## Useful Links

* http://lucidworks.lucidimagination.com/display/solr/Apache+Solr+Reference+Guide
* http://wiki.apache.org/solr/
* http://searchhub.org/dev/2012/10/10/solr-in-action-book-early-access/
* http://www.lucenerevolution.org/2012/sessions-day-2
* http://nolanlawson.com/2012/06/02/comparing-boost-methods-in-solr/
* http://lucene.472066.n3.nabble.com/edismax-bq-ignore-tf-idf-td4016203.html

## Query Parser Ideas

* Use Standard Query Parser for structured queries as it allows a more precise specification?
* Multiple boost function parameters (use bf for additive and boost for multiplicative):
** http://localhost:8983/solr/collection1/select?defType=edismax&wt=json&indent=true&fl=*,score&debug=true&q=*:*&bf=if(tf(manu,belkin),5,0)&bf=if(tf(manu,apple),3,0)