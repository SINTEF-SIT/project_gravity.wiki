The application has a "record" function inside the advanced tab. This gives the ability to record sensor data and send them to a server.

The test cases that were used to evaluate the accuracy of the application is shown in this video: https://www.youtube.com/watch?v=akkzaAUSc6I

A simple java server has been developed to receive sensor data. This is used for gathering and analyzing data from fall testing. For easy debugging and/or statistics use, the server prints out whether the app registred a fall or not.

The server is currently stored in a seperate repository: https://github.com/OleHalvor/GravityServer

Server workflow:
1. listen on a given port
2. receive a connection
3. receive a json-string
3. decode the file to retrieve the test ID and check if the algorithm registered a fall
4. find the lowest available filename with the given test ID. example filenames: ID1NR1 and ID1NR2
5. Write file to disk


