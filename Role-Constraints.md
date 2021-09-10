# Local Role Constraints

Local role constraints are a feature of [CROM](https://github.com/Eden-06/CROM) that allows to constrain the fulfillment of role types.
They consist of two parts:

* **Riehle role constraints** - Connections between role types or role groups that constrain the fulfillment.
They are connections with a implication, prohibition or equivalence semantic regarding the fulfillment of a role type.
In *Framed.io* they are represented as connections with dashed lines.
* **Role groups** - Role groups are containers that group role groups and role types together for the purpose of applying constraints.
They do not have a semantic influence on other connections (e.g relations, aggregations, etc.).
They have a cardinality that constrains the number of nested role types that can be fulfilled.
In  *Framed.io* they are represented as a container with dashed outer lines.


