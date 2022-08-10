# TOC

## Installation

1. Download
```
https://go.neo4j.com/download-thanks.html?edition=community&release=4.4.6&flavour=unix
```
1.  Expand the package into the desired installation directory $NEO. 
1.  Move all JAR files from the $NEO/labs to the $NEO/plugins subdirectory.
```
cp $NEO/labs/apoc-4.3.0.0-core.jar $NEO/plugins/
```
1. Verify the port numbers in the $NEO/conf/neo4j.conf. 
```
#dbms.connector.bolt.listen_address=:7687
#dbms.connector.http.listen_address=:7474
```
1. Create the directory **$NEO/import** to allow the graphs to be imported or exported. 
1. create the file **$NEO/conf/apoc.conf** containing the lines
```
apoc.import.file.enabled=true
apoc.export.file.enabled=true
```
1. Set the initial password for the default "neo4j" user (which is otherwise "neo4j")
```
$NEO/bin/neo4j-admin set-initial-password abcde
```
1. Disable the authentication if necessary by updateing the $NEO/conf/conf.json
```
# Whether requests to Neo4j are authenticated.
# To disable authentication, uncomment this line
dbms.security.auth_enabled=false
```
1. Start the server
```
bin/neo4j console 1> n.log 2> n.err
```
