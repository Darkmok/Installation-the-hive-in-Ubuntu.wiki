# Instalación The Hive Maquina Ubuntu 

# Debemos ingresar como root
su

# Si no hemos configurado el usuario root, ingresamos a usuario root y configuramos la contraseña:
sudo -i
passwd

# Realizamos los siguientes comandos para actualizar
sudo apt-get update -y
sudo apt-get upgrade -y

# Debemos realizar la instalación de curl para ejecutar los comandos posteriores
sudo apt-get install curl

#  Descargamos y agregamos al repositorio Cassandra
curl -fsSL https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
echo "deb http://www.apache.org/dist/cassandra/debian 311x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
curl https://raw.githubusercontent.com/TheHive-Project/TheHive/master/PGP-PUBLIC-KEY | sudo apt-key add -
echo 'deb https://deb.thehive-project.org/ release main' | sudo tee -a /etc/apt/sources.list.d/thehive-project.list

# Realizamos los siguientes comandos para actualizar
sudo apt update -y && sudo apt upgrade -y

# Realizamos la instalación de Java
sudo apt-get install -y openjdk-8-jre-headless -y
echo JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64" | sudo tee -a /etc/environment
export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"

# Realizamos la instalación de Cassandra
sudo apt install cassandra -y
cqlsh localhost 9042

# En la consola de Cassandra ejecutamos lo siguiente:
UPDATE system.local SET cluster_name = 'thp' where key='local';
exit;


nodetool flush

# Debemos modificar el archivo cassandra.yaml
sudo nano /etc/cassandra/cassandra.yaml 

-------------------------------------------------------
cluster_name: 'thp'
listen_address: '127.0.0.1' # address for nodes
rpc_address: '127.0.0.1' # address for clients
hints_directory:  '/var/lib/cassandra/hints'
-------------------------------------------------------

# Reiniciamos y habilitamos el servicio para que inicie con la máquina
sudo systemctl restart cassandra
sudo systemctl enable cassandra

# Si queremos revisar la escucha del puerto debemos instalar net-tools con:
sudo apt install net-tools

# Verificamos
netstat -an | grep 7000

# Instalación de Elastic

sudo apt install elasticsearch -y
sudo systemctl start elasticsearch
sudo systemctl enable elasticsearch

netstat -an | grep 9200

# Instalación The Hive
sudo apt-get install thehive4 -y

sudo chown thehive:thehive -R /opt/thp/thehive/index
sudo chown thehive:thehive -R /opt/thp/thehive/files