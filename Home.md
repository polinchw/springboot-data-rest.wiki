A simple Spring Boot application that uses Spring Data/Rest.  It also has a simple timer that prints out the names in the database.  Docker support is provided.

### Display people in the database
curl http://localhost:8080/people

### Adding a person in the database
curl -i -X POST -H "Content-Type:application/json" -d '{  "firstName" : "Bill",  "lastName" : "Polinchak" }'l http://localhost:8080/people

### Search by a person's last name
http://localhost:8080/restPerson?lastName=Polinchak

### Adding a new order
curl -i -X POST -H "Content-Type:application/json" -d '{ "orderInfo" : "test"}'l http://localhost:8080/orders

### Displaying orders
curl http://localhost:8080/orders