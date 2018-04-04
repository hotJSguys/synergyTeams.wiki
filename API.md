All prefixed with /api

* /authentication
  * GET /local {username: string, password: string}
  * GET /logout

* /user
  * GET /:username => User
  * POST / {username: string, password: string}
  * PUT / {password: string, body: string}
 
* /project
  * GET / {from?: number, limit?: number} => Project[]
  * GET /:projectId => Project
  * POST / {header: string, text: string}
  * PUT /:projectId {header?: string, text?: string}
  * DELETE /:projectId
  * /:projectId/placement
    * POST / string[] (placement names)
    * PUT / DeletePlacementsStructure 
    * DELETE / number[] (placement ids)

* /participation
  * POST / {placementId: number}
  * DELETE /:participationRequestId

```
DeletePlacementsStructure: Array<{
            accept?: number     // id of participationRequest
            decline?: number[]  // ids of participationRequest
            name?: string
            id: number          // placement id
        }>
```
