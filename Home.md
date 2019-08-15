Welcome to the IKON-backend wiki!



| Container Name                   | Internal Port | External Port |
| ---------------------------------| ------------- | --------------|
| MediaWiki Connector (MWC)        | Port 8081     | Port 5434*    |
| Controller                       | Port 3000     | Port 80       |
| Data access layer (DAL)          | Port 8080     | Port 5433*    |
| Database (postgres)              | Port 5432     | Port 5432*    |
| Compute Server (topicextraction) | Port 8082     | Port 5435*    |

*Ports will be closed in the final release version