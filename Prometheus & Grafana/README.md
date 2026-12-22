# Prometheus and Grafana

**Index of Content**

1. [Day 1 - Prometheus Introduction](https://github.com/106-Sam/DevSecOps/tree/main/Prometheus%20%26%20Grafana#day-1---prometheus-introduction)
2. [Day 2 - Node Exporter](https://github.com/106-Sam/DevSecOps/tree/main/Prometheus%20%26%20Grafana#day-2---node-exporter)
3. [Day 3 - Alert Manager](https://github.com/106-Sam/DevSecOps/tree/main/Prometheus%20%26%20Grafana#day-3---alert-manager)


## Day 1 - Prometheus Introduction

We already have a monitoring tool like in Azure, we have Azure Monitoring and in AWS, we have CloudWatch.

- Prometheus is a third party tool, wehere prometheus monitoring is useful for the dynamically infrastructure. Majoring of the companies are using Prometheus and Grafana.
- Prometheus is monitoring tool and Grafana is a visualization too.
- Grafana uses the data from the prometheus to graphically visualise the data.

#### Prometheus 

- Montioring:
  - Monitoring is a systematic process of collecting and recording the activities taking place in a Target Project, then using that recorded values to check if target reaching their objective or not.

- Alerting: 
    - Alert is the outcome of alerting rule in Prometheus.
    - Alert are sent from Prometheus to AlertManager.

We send alert on pager duty or email or team slack etc.

- AlertManager:
  - AlertManager takes in alert from prometheus server. Do the processing on collected data then send Notification as per defined process.


#### Components of Prometheus 

- **Target**: Target is an object, whose metrics are to be monitor.
  
- **Instance**: Endpoint you can scrape is called Instance Eg. 10.10.10.10/3000, 10.10.10.10/3001 ..

- **Job**: Job is a collection of Target/Instance with Same Purpose. Eg. API Server Job for replication servers.
  - Job - apiserver
  - Instance - 10.10.10.10/5000
  - Instance - 10.10.10.10/5010

#### Prometheus Architecture

![alt text](files/image.png)

Prometheus Server , this server has few components:

- **Retrieval** 🡺 it will retrieve the metrics from the instance, targets and jobs
This will store in the metrics in the storage in the time series DB, to store the custom metrics or metrics

- This time series DB is accepting the metrics and further will be store on the node, where the Prometheus is running and that is basically store on the Disk, either that is HDD or SSD
  
- This Metrics, which time series have, must be retrieved by the HTTP Server, either you can use promp QL to retrieve the db from the time series or API.
  
- Then further HTTP server will send the report to Data Visualization tool or Alert Manager
  
- **Jobs/Exporter** : These are basically the Prometheus targets , jobs is a combination of multiple instances, Prometheus also supports exporter, exporter use to retrieve the data from windows / linux / Mac os, there are multiple exporters are available. And the retrieval from the Prometheus basically pull the metrics from jobs/exporter
 
*Note: the jobs and exporter which are running the target, they are not pushing the metric, instead Retrieval component is pulling the metric, you don’t need to install any agent on the target machine.
*
- **Push gateway** : this component will retrieve from shot live jobs like, corn job, scheduler jobs etc.,  it is not permanent component , once retrieval data scrap the data from push gateway, push gateway will be destroyed

- **Service Discovery** : there are multiple instances, like Kubernetes  etc., it may scale up and scale down. This component will discover the instances which scale up and scale down. Again retrieval will retrieve the data which is discover.

- **Data Visualization/ Export**: to view the metrics we will be using this components. 
Alert Manager: this will basically retrieve the alerts from Promethus server. Prometheus don’t have Native tool to push alerts directly to customer. Alert manager will help to push alerts to customers, using Pager duty, email, incident ticket etc.,


#### Node Exporter Examples 

![alt text](files/image1.png)

![alt text](files/image2.png)

Note: you don’t need to write any code to get this kind of metrics, this is already available , you just need to use this parameters

Whenever you are working any application you have to use “Client library” and for machine, like linux and windows you have to use node exporters

Database exporter
Messaging exporter
Batch process exporter
++orter
Etc.,


#### Prometheus Installation Types:

- Install Prometheus using Docker Conataienr
- Install Prometheus using Pre-Compiled Binaries
- Install Prometheus using Configuration Management Tools - (Community)
  - Ansible
  - Chef
  - Puppet
  - SaltStack
- Prometheus with Kubernetes (Custom Installation)

- [Download link](https://prometheus.io/download/)

`tar -xvf prometheus_linux.tar.gz`
`cd Prometheus/`
`./Prometheus`

- Prometheus in backend uses GO language.

- Prometheus Web UI can be surfed on `https://<ip>:9090/`
- It uses prompt QL language for filtering
- `Status > Target health (from drop down)` - It shows the target machines health
- By default, Prometheus montiors the local machine 
- `Status > Service Discovery` - it shows all the services discovered, by default, it is prometheus as it taking metric from the local machines itself.
- `Status > Runtime & Build Information` - Information about the target machine like version, go version
- `Status > TSDB status` - the data is stored over there
- `Status > Commandline flags` - by default prometheus used those values to start the prometheus application. 
- `Status > Configuration ` - It has all the configurations like scarpe time and all.
- `Status > AlertManager Discovery` - it shows the connection with AlertManager.
- `Prometheus.yml`  is the main configuration file.
- By default, AlertManager runs on 9093 and prometheus runs on 9090


#### What are Prometheus Exporters ?

Every machines needs to have an Exporter as its the how we can monitor. There are lots of exports

List doc [link](https://prometheus.io/download/)

- We need node exporter to install the other exporters. 
  
![alt text](image3.png)

- Installation of Node Exporter [link](https://prometheus.io/download/#:~:text=f530dea75439c457863816f55224ee86986e6d6e68eb5ba820a0a4c6dcde39c1-,node_exporter,-Exporter%20for%20machine)
- `wget` and extract the `.tar.gz file`
- `scrape_config` from prometheus.yml that where we create the job by copyin the same format.
- The default port number of Node_exporter is 3100.

## Day 2 - Node Exporter

- Once we install a prometheus software on a machine it becomes prometheus server.
- If workernode are in different Vnet/VPC than Prometheus. Hence, we need to do the VPC peering/transit gateway/VPN etc.
- To add an worker node to `Prometheus server` we need to install `Node-Expoter` in the worker node.
  
  #### Node Exporter

- The job of `Node Exporter` is to gather all metrics from this workernode and convert into Prometheus understandable format.
  
#### Installation of Node Exporter

- Installation of Node Exporter [link](https://prometheus.io/download/#:~:text=f530dea75439c457863816f55224ee86986e6d6e68eb5ba820a0a4c6dcde39c1-,node_exporter,-Exporter%20for%20machine)
- `wget` and extract the `.tar.gz file` and run the binary.
- `scrape_config` from prometheus.yml that where we create the job by copyin the same format and editing it with the private Ip address of the node exporters with there port numbers. 
- If its connected to prometheus GUI server, we need to get UP state. 
- Every 15 seconds the data is scraped from the machines.
- The default port number of Node_exporter is 9100.

To detech the node exporter we need to create a service for node exporter or else, if we restart the server the node exporter will not start th node_exporter.

Create a another worker node.


#### Alert Manager

Whenever there is an alert manager has to fire an alert 

To downlaod alert manager 
- go to https://prometheus.io/download/#:~:text=425a8f6abe9c251f3534803b45db1af59bda57449e2c294df3250b78085546a8-,alertmanager,-Prometheus%20Alertmanager

- Install it via `wget` (we can install alert manager anywhere even in prometheus server or seperate server but if seperate server then we need to provide its IP address in the promethues server's YAML file.)
- `cd` into alertmanager file after extracting `tar -xvf filename.tar.gz` 
- Execute the alertmanager's binary file to start it. 
- Default port number of AlertManager is 9093.
- Now, we need to integrate the alertmanager with the prometheus server. By editing the `prometheus.yml` file, where alertmanager configuartion is mentioned. 
- Under that alertmanager configurations, set the target to `localhost:9093` if installed on prometheus server. If not use `<Public/PrivateIPAddress>:9093` based on the established communication between them.
- Restart the Prometheus after the alertmanagers configuration.

We use this alert manager to send alert via mail, teams/slack channel or pagerduty.

## Day 3 - Alert Manager

#### How to setup AlertManager to send notification to the Email

- Setup Prometheus server and Node Exporter and update the `prometheus.yml` file.

- Wget alertmanager from https://prometheus.io/download/ and Extract it then change the prometheus.yml file.

- Restart the prometheus server if its already started.

- PromptQL `up{job="node_exporter"} == 0` to know the down servers.

- We need to write the alert rule default filename `first_rules.yml` or `second_rules.yml` . Incase we used other name then we need to change the name in `prometheus.yml` under rules_files: lines.

filename: first_rules.yml
``` yml
groups: 
  - name: node_alert
    rules:
      - alert: node_exporter_status
        expr: up{job=="node_exporter" == 0} #node_exporter is the name given to nodes.
        labels: 
          severity: critical
```

- uncomment/rename the rules column 
- after making the changes we always need to restart the prometheus server.
- we can write multiple rules
- now shutdown the node exporter server for demonstration.