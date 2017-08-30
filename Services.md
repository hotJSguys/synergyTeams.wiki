
* сервис аутентификации (почти дефолтный, на /api/authentication)
* Все rest-сервисы на /api/<имя сервиса>
* по схеме имя: {модель данных}
* * participations: {username, projectId: int} олицетворяет то, что username принимает участие в projectId
* * projects: {id: int, header, text, creator}
* * taggings: {tag:string, projectId} олицетворяет то, что projectId помечен тегом name (name из фиксированного списка)
* * users: {username, body: string}