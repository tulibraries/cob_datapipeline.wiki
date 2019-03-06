 Airflow approach

Jobs scheduled on periodic basis - not 
Reach out to data sources, extraxt them from current place, transform, load 

*OAI Harvest* - Series of python scripts, sometimes call out to other scripts.

* Date of last harvest is maintain in Airflow
* Sickle (python lib) does the OAI harvesting
* Sickle hits Ex Libris alma  endpoint.
* In memory, iterates over all records fomr this harvest (transparently handling resumption_tokens) and splits deletes from update/creates, and when all OAI records are consumed, writes two xml files, one for deletes, and one for creates/updates.
* Prepares solr for updates
  * don't serve up data until we're ready - pause replication
 
* Use traject to send new records to solr
  * airflow configuration tracks which solr to send to
  * traject needs to be installed locally - grabbed the tul_cob version 
  * dumb stuff - rvm, bundler, etc 
  * run traject on create/updates? delete?
  * run airflow task to delete records? after every delete?
  * once those have completed successfully, archive 2 xml files.
  * update last harvest date
  * turn solr replication back on

 
*Broader Questions*
? Infrastructure where this runs
? What does airflow-qa point to? solrcloud-qa?

3 tier system environment
* qa (CD on merge to master)
* stage (CD on merge to release-candidate)
* prod (CD on release)

? How do we deploy Airflow?
  - Terraform building the box
  - ansible adds airflow and known dags
  - circle_ci/travis handles CD to stage based on tags

? What happens when a single record fails
? What happens when Alma OAI fails
? Solr changes?
? Just one aspect of pulling marc from Alma
? need to use our patched traject
? How to decide which version of tul_cob/ traject configs to use
? What happens when a single record fails
? What happens when Alma OAI fails
? RVM / bundler stuff seems like it should be handle Ansible?
? When should we commit? Soounds like At the end of it all?
? What does notification look like
? Is a separate repo for each dag what we actually need?
? 


  

