# ELK Stack

## Intro
The ELK stack is comprised of the three main components:

Elasticsearch - Used to search the data
Logstash - Takes in and reads the logs
Kibana - Visualizes the data

The whole stack works together to handle large amounts of data in real time.

## Installation

### Prerequisites for installation:

1. Install Java:

 	sudo apt-get install openjdk-7-jre-headless

Verify installation:

	java -version

2. Update Linux packages:

	sudo apt-get update && sudo apt-get upgrade

### Installing Elasticsearch 

To begin the process of installing Elasticsearch, add the following repository key:

	wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -

Add the following Elasticsearch list to the key:

	echo "deb http://packages.elastic.co/elasticsearch/2.x/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-2.x.list

	sudo apt-get update

Install:

	sudo apt-get install -y elasticsearch

Elasticsearch is now installed. Let's edit the configuration:

	sudo vi /etc/elasticsearch/elasticsearch.yml

Now, we will want to restrict access to our Elasticsearch instance (port 9200). With the .yml open, find the network.host line, uncomment it, and replace its value with "localhost"

	network.host: localhost

Start service:

	sudo service elasticsearch start

Test the service

	curl localhost:9200

The run the following command to start Elasticsearch on boot up:

	sudo update-rc.d elasticsearch defaults 95 10

### Installing Logstash

The Logstash package is available from the same repository as Elasticsearch, and we already installed that public key, so let's create the Logstash source list:

	echo 'deb http://packages.elastic.co/logstash/2.2/debian stable main' | sudo tee /etc/apt/sources.list.d/logstash-2.2.x.list

Update your apt package database:

	sudo apt-get update

Install Logstash

	sudo apt-get install logstash

Ensure that logstash will autoboot on start:

	sudo update-rc.d logstash defaults 97 8

Start logstash:

	sudo service logstash start

Redirect the System logs to Logstash:
Create the file "logstash-syslog.conf" in:

	/etc/logstash/conf.d/logstash-syslog.conf

Copy and paste the following code into the .conf file:

	input {
				file {
					path => [ "/var/log/*.log", "/var/log/messages", "/var/log/syslog" ]
					type => "syslog"
				}
	}

	output {
					elasticsearch { host => localhost }
					stdout { codec => rubydebug }
	}

	The configuration above tells Logstash to collect all files with .log extention in /var/log, /var/log/messages and /var/log/syslog.

	Next, we will create a filter to prevent Elasticsearch to store logs in the message field and simplify the analysis.

		filter {
						if [type] == "syslog" {
							grok {
								match => { "message" => "%{SYSLOGTIMESTAMP:syslog_timestamp} %{SYSLOGHOST:syslog_hostname} %{DATA:syslog_program}(?:\[%{POSINT:syslog_pid}\])?: %{GREEDYDATA:syslog_message}" }
								add_field => [ "received_at", "%{@timestamp}" ]
								add_field => [ "received_from", "%{host}" ]
							}
						syslog_pri { }
						date {
							match => [ "syslog_timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
						}
						}
		}

Next, point logstash to the correct config file:

	cd /opt/logstash
	bin/logstash -f /etc/logstash/conf.d/logstash-syslog.conf

Finally, restart logstash

	sudo service logstash restart

### Installing Kibana

Create the Kibana source list:

	echo "deb http://packages.elastic.co/kibana/4.4/debian stable main" | sudo tee -a /etc/apt/sources.list.d/kibana-4.4.x.list

Update your apt package database:

	sudo apt-get update

Install Kibana

	sudo apt-get install -y kibana

Go to /opt/kibana/config

	cd /opt/kibana/config

Edit the config file and make the appropriate changes:
Example:

	server.port: 6501
	server.host "localhost"

Auto start:

	sudo update-rc.d kibana defaults 96 9