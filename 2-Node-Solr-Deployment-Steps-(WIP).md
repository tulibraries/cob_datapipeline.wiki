Airflow builds, deployments, runs

Stage:
- Infrastructure: Terraform-built / updated VMs as appropriate (1 VM)
  - Mount for harvested data
  - VM for Airflow
  - within stage, same VM for Airflow database
  - `ansible-server-playbook` runs
- Airflow code deploy: 
  - ansible playbook for bare bones airflow deployment
- Deploy our airflow DAGS
  - use the above playbook, but point at git repos for various DAGs we copy to Airflow staging VM
  - whenever airflow DAG git repo PR => Airflow Staging? Master => Airflow Staging? Releases => Airflow Prod?