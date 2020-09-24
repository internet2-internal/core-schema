# core-schema

## TAP Core Person Schema

The [TAP Core Person Schema](tap-core-person-schema.adoc) defines a dictionary of common
attributes used across various components of the TAP portfolio. The
authoritative Core Schema is abstract -- it cannot be used directly, but is
best thought of as an *attribute library* that can be used to construct other
documents.

The following types of documents are defined as part of the Core Schema library:

* **Representations**: Mappings of the Core Schema to a specific form, such as
  JSON, XML, or YAML.
  * [TAP Core Person Schema: How to Create a JSON Representation](tap-core-person-schema-create-json-representation.adoc) (CS-JSON)

* **Profiles**: Selections of Core Schema attributes for a particular purpose.

* **Protocols**: A specification for implementation, based on a Representation
  and perhaps a Profile. Of all the Core Schema documents, only Protocols are
  actually implementable in software.

As an example, the **eduPerson LDAP Schema** would be a *Protocol* that
references the *eduPerson Profile* and the *LDAP Representation*.
