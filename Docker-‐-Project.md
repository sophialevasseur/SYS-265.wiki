# Installing Elasticsearch on Docker

## Pulling the image
* `docker pull docker.elastic.co/elasticsearch/elasticsearch-wolfi:9.3.0`

## Create a new directory in docker01
* Navigate to github and create a new directory named project in docker named project
* Create two files with the following code: 
    * docker-compose.yml   ---> Code Link: https://github.com/elastic/elasticsearch/blob/main/docs/reference/setup/install/docker/docker-compose.yml

    * .env                 ---> Code Link: https://github.com/elastic/elasticsearch/blob/main/docs/reference/setup/install/docker/.env

* In your .env file, create your Elasticsearch and Kibana passwords

***
<img width="580" height="255" alt="image" src="https://github.com/user-attachments/assets/9d3f840e-98c5-4f5e-85da-9c8ee5181de3" />

***


* on your docker vm pull the new directory to your vm with the following command
    * `git pull`

* When you ls in your new project directory, notice how .env isn't visible. This is because it is a hidden file containing passwords and sensitive info. If you `cat .env` you should be able to see it. 

***
<img width="631" height="596" alt="image" src="https://github.com/user-attachments/assets/198e1e56-f06a-494f-807f-bf8a49bb9edb" />

***

## Edit the .env to add the stack version and change the port 
* Stack version: **9.3.0**
* add a hashtag on the first port and take the hashtag away from the second port/ip

***
<img width="440" height="124" alt="image" src="https://github.com/user-attachments/assets/f9101f8a-d4b6-429d-80dd-66247bb8766c" />

***

<img width="279" height="146" alt="image" src="https://github.com/user-attachments/assets/e6842835-b52f-413c-9024-1adf7122ea81" />

***

# Starting, stopping, and or removing the Cluster
* Start the cluster
    * `docker-compose up -d`
* Stopping the cluster
    * `docker compose down`
* Removing the cluster
     * `docker compose down -v`

***
<img width="837" height="554" alt="image" src="https://github.com/user-attachments/assets/92454336-eb95-45ab-be5a-7632a5950e13" />

***
### Ow.
* Cute pic of my VM getting destroyed: 

***
<img width="1369" height="373" alt="image" src="https://github.com/user-attachments/assets/00425e8c-6398-4ec7-aa18-1b3396de237d" />

***

# FIXED!!!!
* Once I got my VMs back up, I was able to rerun the docker up command!
* Below is a curl command from my VM and the other is from my mgmt vm. 

***
<img width="793" height="278" alt="image" src="https://github.com/user-attachments/assets/97520c27-3016-410f-9ec9-39f328d5b3fb" />

***
<img width="407" height="344" alt="image" src="https://github.com/user-attachments/assets/7a0a06e2-b432-4765-a88c-f9a2cb0b696f" />

***


## Note: 
* To stop the cluster, run `docker-compose down`. 
* The data in the Docker volumes is preserved and loaded when you restart the cluster with `docker-compose up`. 
* To delete the data volumes when you bring down the cluster, specify the -v option: `docker-compose down -v`.

# References: 
https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-compose
https://www.elastic.co/guide/en/elasticsearch/reference/7.5/docker.html 

***

***

***

***

***
