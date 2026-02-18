# Installing Elasticsearch on Docker

# Pulling the image
* `docker pull docker.elastic.co/elasticsearch/elasticsearch:8.12.2`

# Creating a new docker network
* `docker network create elastic || true`

# This runs an elasticsearch docker container with security enabled and configured on a single node
docker run -d --name elasticsearch \
  --network elastic \
  -p 9200:9200 -p 9300:9300 \
  -e "discovery.type=single-node" \
  -e "ELASTIC_PASSWORD=ChangeMe123!" \
  -e "xpack.security.enabled=true" \
  -e "xpack.security.http.ssl.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  -v esdata:/usr/share/elasticsearch/data \
  docker.elastic.co/elasticsearch/elasticsearch:8.12.2

# This command verifies that Elasticsearch is installed and running.
* `docker ps -a –filter “name=elasticsearch”`



***

***

***

***


# Starting a single node cluster with Docker
* `docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.5.2`

# Starting a multinode cluster with Docker Compose
* Create a docker-compose.yml file: 
* Start Docker Compose to bring up the file:
> `docker-compose up`

* Run the following command to see if the nodes are up and running
> `curl -X GET "localhost:9200/_cat/nodes?v&pretty"`

## Note: 
* To stop the cluster, run `docker-compose down`. 
* The data in the Docker volumes is preserved and loaded when you restart the cluster with `docker-compose up`. 
* To delete the data volumes when you bring down the cluster, specify the -v option: `docker-compose down -v`.

# 


References: 
https://www.elastic.co/guide/en/elasticsearch/reference/7.5/docker.html 

***

***
