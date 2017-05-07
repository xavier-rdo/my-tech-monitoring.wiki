# Entities : 

    - Users
    - Technical Resources : title, header (abstract, summary), resourceLink, private notes, tags, illustration (img)
    - Resource tags
    - Resource private notes (a user can post private notes about his/her own resources)

# Functionalities : 

    - Login/authorization
    - Search engine
    - Tag filtering
    - File uploads to Backend

# Use cases : 

## User's account

- as an anonymous user, i can sign up (register)
- as an anonymous user, i can sign in (login)
- as an authenticated user, i can edit my account
- as an authenticated user, i can log out

## Web resources

- as an anonymous user, i can see all web resources (who the author may be)
- as an authenticated user, i can see the complete list of my resources, edit mines or create new ones

# API endpoints

<table>
  <tr>
    <th>Method</th>
    <th>URI</th>
    <th>Authenticated required?</th>
    <th>Comment</th>
  </tr>
  <tr>
    <td>POST</td>
    <td>/api/users/signup</td>
    <td>No</td>
    <td>JWT must be set after signup</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/api/users/signin</td>
    <td>No</td>
    <td>JWT must be set after signin</td>
  </tr>
  <tr>
    <td><strike>GET</strike></td>
    <td><strike>/api/users/logout</strike></td>
    <td>Yes</td>
    <td>Logout is handled on the Frontend if JWT is persisted in browser storage</td>
  </tr>
  <tr>
    <td>PATCH</td>
    <td>/api/users</td>
    <td>Yes</td>
    <td>Edit my account (no user identifier param, as information is available in JWT)</td>
  </tr>
  <tr>
    <td>PATCH</td>
    <td>/api/users/reset-password</td>
    <td>Yes</td>
    <td>Edit my password (no user identifier param, as information is available in JWT)</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/technical-resources</td>
    <td>No</td>
    <td>Universal resources. Pagination. Search (label, tags, tools).</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/technical-resources/:id</td>
    <td>No</td>
    <td>@todo later: Introduce slug instead of id. 404 if not found.</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/api/users/technical-resources/:username</td>
    <td>No</td>
    <td>Technical resources for a given user. Pagination. Search (label and/or tags).</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/api/technical-resources</td>
    <td>Yes</td>
    <td></td>
  </tr>
</table>

# Technical considerations : 

    - REST API: error codes & labels, pagination, etc.
    - Backend API HTTP cache (Express.js/Node.js)
    - CORS (Cross Origin Resource Sharing)
    - Server Side Rendering
    - JWT authorizations
    - e2E testing
    - Test Redux sagas
    - Prod, test & dev configs