Using the guide here, https://docs.swift.org/getting-started-swift-server/tutorials/getting-started-swift-server/

Launching postgres, `docker compose up postgres`


#### Testing the Service with Powershell
Post a TODO

`Invoke-RestMethod -Uri http://localhost:8080/api/todos -Method POST -ContentType "application/json" -Body (@{ contents = "my first todo" } | ConvertTo-Json)`

Query for all TODO's

`curl.exe localhost:8080/api/todos`
