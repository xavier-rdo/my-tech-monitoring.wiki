# Entities : 

    - Users
    - Technical Resources : title, header (abstract, summary), resourceLink, private notes, tags, illustration (img)
    - Resource tags
    - Resource private notes
    - Tools (Framework, libs, Languages, etc.). A technical resource can deal with many tools (m:m)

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
</table>

# Technical considerations : 

    - REST API
    - CORS (Cross Origin Resource Sharing)
    - Server Side Rendering
    - JWT authorizations