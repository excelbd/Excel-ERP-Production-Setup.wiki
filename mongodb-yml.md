```
version: '3.7'

services:
  global-mongodb:
    image: 'bitnami/mongodb:4.2.8'
    environment:
      - "MONGODB_ROOT_PASSWORD=admin2022"
      - "MONGODB_USERNAME=rma-server"
      - "MONGODB_PASSWORD=admin2022"
      - "MONGODB_DATABASE=rma-server"
    volumes:
      - 'mongodb-vol:/bitnami/mongodb'
    networks:
      - mongodb-network
    deploy:
      restart_policy:
        condition: on-failure

volumes:
  mongodb-vol:

networks:
  mongodb-network:
    name: mongodb-network
    attachable: true
```