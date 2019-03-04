Airflow builds, deployments, runs

Stage:
- Infrastructure: Terraform-built / updated VMs as appropriate (1 VM)
  - Mount for harvested data
  - VM for Airflow
  - within stage, same VM for Airflow database
  - `ansible-server-playbook` runs
- Airflow code (from official airflow releases) deploy: 
  - ansible playbook for bare bones airflow deployment
  - set up system-level airflow configs (logs, etc.)
- Integration tests / Data QA testing (future?)
  - at the DAG repo level (future? manual?)
- Deploy our airflow DAGS
  - use the above playbook, but point at git repos for various DAGs we copy to Airflow staging VM
  - whenever airflow DAG git repo has PR or Master merge (or release?) with 'airflow-stage' flag, that triggers ansible-play run that updates DAGs on Airflow Stage
- Dev eyeball test

TUL Cob Stage => Airflow Stage Overlaps:
- Solr Schema.xml update(s)
- Traject configuration / mapping update(s) (i.e. `indexing_config.rb` changes)
- Solr replication config update(s) (rare)

Questions:
- Currently, presume dev will deploy DAG changes in coordination with any jobs running on the existing DAG in stage; would like better automated orchestration of this in the future;
- 