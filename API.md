All prefixed with /api

* /authentication
  * GET /local {username: string, password: string}
  * GET /logout

* /user
  * GET /:username => User
  * POST / {username: string, password: string}
  * PUT / {password: string, body: string}
  * POST /participate/:placementId
  * DELETE /participate/:participationRequestId
 
* /project
  * GET / => Project[]
  * GET /:projectId => Project
  * POST / {header: string, text: string}
  * PUT /:projectId {header?: string, text?: string}
  * DELETE /:projectId
  * /:projectId/placement
    * POST / string[] (placement names)
    * PUT / Array<{
            accept?: number     // id of participationRequest
            decline?: number[]  // ids of participationRequest
            name?: string
            id: number          // placement id
        }>
    * DELETE / number[] (placement ids)
* /participation
  * POST / {placementId: number}
  * DELETE /:participationRequestId