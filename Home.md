# Spring Boot Rest Application

## Display people in the database
curl http://localhost:8080/people

## Adding a person in the database
curl -i -X POST -H "Content-Type:application/json" -d '{  "firstName" : "Bill",  "lastName" : "Polinchak" }'l http://localhost:8080/people

## Search by a person's last name
http://localhost:8080/restPerson?lastName=Polinchak