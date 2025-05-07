
## Estrategiascon estándares del BdB y Personal

###  Aprovecha Pipeline de IaC del BdB:

* CloudFront -> Frontend
* ECS - EC2 (Imagen Docker JDK 21) -> Backend 
* RDS - Postgresql - BD Relacional
* SecretManager - Secretos Confluence

### Aprovechando la Dockerización - Containers
* Dockerización de proyecto Front
* Dockerización de Proyecto Back
* Dockerización de BD 

Todo va al DockerHub y a la hora de exec obligar agregar variables de entorno como URLConfluence, APIToken Confluence

