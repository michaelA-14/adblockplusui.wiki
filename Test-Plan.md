Welcome to the adblockplusui wiki!

* Check 2xx server code returns current date
* Check that server request is sent at the hour
* Check json syntax in json validator:
{
id: "1",
timestamp: "2023-01-01"
}


1. 2xx code = current date
2. 3xx code = retry request after 1 min
3. 5xx code = retry request after 1 min
4. 4xx code = no id & timestamp (no further request sent)

* What is the purpose of the server returning timestamps?
* Will the server send a new request from the time the browser is opened?
* Does the timer for sending requests reset each each time the browser is closed?
* If a 4xx code is returned, does closing and reopening the browser reset the server to start sending requests again?