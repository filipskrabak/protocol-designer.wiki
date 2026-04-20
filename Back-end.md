# Back-end (FastAPI)

The back-end is built on FastAPI, SQLAlchemy and Alembic. 

The database credentials, along with SECRET_KEY for auth are defined in the `docker-compose.yml` file.


## Swagger documentation

Swagger documentation for API with schemas and examples is [available online on SwaggerHub](https://app.swaggerhub.com/apis/FilipSkrabak/protocol-designer_api/1.0.0#/).

## Endpoints

Endpoints are handled in the `/endpoints` folder. 

### Users
- `POST /register` - create a user
- `POST /login` - login as a user
- `GET /users/current` - retrieves current user data from database
- `DELETE /users/{user_id}` - delete a user (currently unused in the front-end)

### Protocols
- `GET /protocols` - gets all protocols of a user
- `POST /protocols` - create a single protocol entry
- `GET /protocols/{protocol_id}` - retrieve information about a single protocol by id
- `PUT /protocols/{protocol_id}` - update a protocol by id
- `DELETE /protocols/{protocol_id}` - delete a protocol by id
- `POST /protocols/{protocol_id}/upload` - upload a protocol file (svg) to static folder

### Protocol Encapsulations
- `POST /protocol-encapsulations` - create an encapsulation (protocol id - parent pair)
- `GET /protocol-encapsualation/{protocol_id}` - get information about a single encapsulation by protocol id
- `PUT /protocol-encapsulations/{encapsulation_id}` - update protocol encapsulation data by its id
- `DELETE /protocol-encapsulations/{encapsulation_id}` - delete by its id
- `GET /protocol-encapsulations/{protocol_id}/breadcrumbs` - get encapsulation breadcrumbs for a protocol (creates an orderd array of protocols)
- `GET /protocol-encapsulations/{protocol_id}/tree` - creates an encapsulation tree (parent) for a protocol id

### FSM Analysis
- `POST /fsm/check-guards` - checks whether two guard expressions can be satisfied simultaneously (non-determinism check) using Z3
- `POST /fsm/check-completeness` - checks whether a set of guards covers all possible cases (gap/deadlock check) using Z3

### CPN Analysis
- `POST /api/cpn/cpnpy-analyze` - runs full CPN state-space analysis via cpnpy (state counts, dead markings, liveness, place bounds)

## CRUD

Endpoints and CRUD code have been separated in this application. The CRUD code is located in the `/crud` folder for each endpoint.

Some interesting code can be highlighted from `/crud/protocol_encapsulations.py`:

### Encapsulation tree creation
Creating a tree for encapsulation visualization is coded using recursion. This tree holds a references to its parent. The stop condition is when there are no more protocols found (HTTPException is raised and caught).

```
async def read_protocol_encapsulation_tree(protocol_id, db: Session):
    try:
        protocol_encapsulation_models = db.query(ProtocolEncapsulation).filter(ProtocolEncapsulation.protocol_id == protocol_id).all()
    except NoResultFound:
        raise HTTPException(status_code=404, detail=f"Protocol encapsulation for {protocol_id} not found")

    try:
        protocol = db.query(Protocol).filter(Protocol.id == protocol_id).one()
    except NoResultFound:
        raise HTTPException(status_code=404, detail=f"Protocol {protocol_id} not found")

    protocol_tree = protocol.__dict__

    protocol_tree['parents'] = []

    for protocol_encapsulation in protocol_encapsulation_models:
        try:
            protocol_tree['parents'].append(await read_protocol_encapsulation_tree(protocol_encapsulation.parent_protocol_id, db))
        except HTTPException:
            pass
    return protocol_tree
```

### Breadcrumbs creation
The code below is responsible for creating an array of protocol breadcrumbs by traversing the database table by parent reference. This time its not using recursion but it's done iteratively.
```
async def read_protocol_encapsulation_breadcrumbs(protocol_id, db: Session) -> list[list[ProtocolOut]]:
    try:
        protocol_encapsulation_models = db.query(ProtocolEncapsulation).filter(ProtocolEncapsulation.protocol_id == protocol_id).all()
    except NoResultFound:
        raise HTTPException(status_code=404, detail=f"Protocol {protocol_id} not found")

    breadcrumbs = []

    current_breadcrumbs = []

    for protocol_encapsulation in protocol_encapsulation_models:
        current_breadcrumbs.append(protocol_encapsulation.parent_protocol)

    breadcrumbs.append(deepcopy(current_breadcrumbs))

    while breadcrumbs[-1]:
        current_breadcrumbs = []

        for protocol in breadcrumbs[-1]:
            try:
                protocol_encapsulation_models = db.query(ProtocolEncapsulation).filter(ProtocolEncapsulation.protocol_id == protocol.id).all()
            except NoResultFound:
                break

            for protocol_encapsulation in protocol_encapsulation_models:
                if protocol_encapsulation.parent_protocol not in current_breadcrumbs:
                    current_breadcrumbs.append(protocol_encapsulation.parent_protocol)

        breadcrumbs.append(deepcopy(current_breadcrumbs))

    breadcrumbs.pop()

    return breadcrumbs
```

## Schemas and Models

Schemas can be found in the `/schemas.py` file. 
The models are located in `/models.py` file.

Documentation for these is not needed as they are self-explanatory.

## Authentication

Authentication in this project uses JWT (JSON Web Tokens)
The authentication code can be found in the `/auth` folder.

The `jwthandler.py` is responsible for creating an access token for the user. Email is used in the payload and the user is then searched for based on it. 

The `users.py` verifies the password and gets the user data. Is also has a function for validating a user (used for logging in).

## Migrations

For migrations, Alembic was chosen. The migrations can be found in the `/alembic/versions` folder.