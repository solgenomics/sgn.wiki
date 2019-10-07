# User Management

## Overview

Breedbase contains a system for managing users, their authentication information, their roles (authorization information) and meta information, such as their lists and datasets.

## Implementation

The user information is stored in a schema called `sgn_schema`, with the main table being `sp_person`, which contains username, password, first and last name, and similar information.

The password is stored encrypted with the `crypt` function, including salt (using `gen_salt('bf')`).

Roles can be defined in the `sp_roles` tables and associated to users through the `sp_person_roles` table. The system has 4 standard roles defined that are required for basic operation: 
- `curator`, the super user 
- `submitter`, a user with read/write privileges
- `user`, a user with read-only privileges
- `sequencer`, a deprecated user (only used in the SGN database)

For each breeding program, and additional role is defined, usually with the breeding program short name. These breeding program specific roles are used to enforce breeding program level authorizations.

## Web interface

The following web interfaces are available:

- user account creation

- user account editing

- user password reset

- login

## Command-line interface



