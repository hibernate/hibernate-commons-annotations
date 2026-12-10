Hibernate Commons Annotations
==================================================

Description
-----------

Hibernate Commons Annotations is a utility project used by several Hibernate projects;
as a user of Hibernate libraries you probably are not going to use this directly.

Its first scope is to support Java Generics type discovery.
Its second scope is to support Java Annotations overriding through XML files
(mainly but not conceptually limited to).

Requirements
------------
Since version 6.0 this project requires Java 11.

Release Instructions
------------

Ensure JIRA is up to date and reflecting the state of the branch being released.

Start a release from [Publish release or snapshot](https://github.com/hibernate/hibernate-commons-annotations/actions/workflows/publish.yml).
The workflow marks the HCANN version released after Maven Central promotion.
See the [shared publishing guide](https://github.com/hibernate/.github/blob/main/PUBLISHING.md) for inputs and recovery.

Contact
------------

Latest Documentation:

This project has no documentation per se, because of its internal use focus.
Please ask questions to the technical support forum.

Bug Reports:

   Hibernate JIRA (preferred): https://hibernate.atlassian.net

Or contact us via chat, mailing list, etc as described on:

   http://hibernate.org/community/

Free, volunteers based technical support:

   https://discourse.hibernate.org


Notes
-----------

If you want to contribute, go to http://www.hibernate.org/

This software and its documentation are distributed under the terms of the
Apache License Version 2.0.
N.B. older versions of this library used a different license: LGPL 2.1.
