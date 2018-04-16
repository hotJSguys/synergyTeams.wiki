All prefixed with /api

* /authentication
  * GET /local {username: string, password: string}
  * GET /test => 401 or 200
  * GET /logout

* /user
  * GET /:username => User
  * POST / {username: string, password: string}
  * PUT / {password?: string, body?: string, email?: string}
 
* /project
  * GET / {from?: number, limit?: number} => Project[]
  * GET /:projectId => Project
  * POST / {header: string, text: string}
  * PUT /:projectId {header?: string, text?: string}
  * DELETE /:projectId

* /project/:projectId/placement
  * POST / string[] (placement names)
  * PUT / PlacementUpdate[]
  * DELETE / number[] (placement ids)
```typescript
interface PlacementUpdate {
    accept?: number     // id of participationRequest
    decline?: number[]  // ids of participationRequests
    name?: string
    id: number          // placement id
}

```

* /participation
  * POST / {placementId: number}
  * DELETE /:participationRequestId

