# TAP Attribute Terminology

## TAP Attribute Dictionary

The [TAP Attribute Dictionary](tap-core-person-schema.adoc) defines a dictionary of common
attributes used across various components of the TAP portfolio. The
normative specification of the TAP Attribute Dictionary is abstract -- it cannot be used directly, but is
best thought of as an *attribute library* that can be used to construct othe documents.

The following types of documents are defined as part of the TAP Attribute Dictionary:



* **Formatting**: Mappings of the TAP Attribute Dictionary entries to a specific form, such as
  JSON, XML, or YAML.
  * [TAP Attribute Dictionary: How to Create a JSON Representation](tap-core-person-schema-create-json-representation.adoc) (CS-JSON)

* **Protocols**: A specification for implementation, based on a Representation
  and perhaps a Profile. Of all the Core Schema documents, only Protocols are
  actually implementable in software.

As an example, **eduPerson LDAP** would be the eduPerson schema expressed in the **format** specified in RFC4519 LDAP Schema for User Applications for use with the LDAPv3 **Protocol** 
