Status Board consists of two main parts
 - **REST API**
   - Management of monitored configurations
   - restart of monitoring
   - status retrieval (current  and history)
   - exposes Prometheus runtime metrics
 - **Monitoring Core**
   - Performs actual monitoring of services
   - persists state history
   - sends notifications

Latest architecture designs together with POC proposals available on [Miro Board](https://miro.com/app/board/uXjVKN0iFMU=/)