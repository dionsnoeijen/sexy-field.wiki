## Application configuration file

```
application:
  name: My application
  handle: myApplication
  languages:
    - nl_NL
    - en_EN
```

## Language configuration file

```
language:
  - nl_NL
  - en_EN
```

## Field configuration files

### DateTimeField
```
field:
  name: Created
  handle: created
  type: DateTimeField
  generator:
    entity:
      validator:
        NotBlank: ~
      event:
        - prePersist
        - preUpdate
  form:
    all:
      label: Creation date
```

### TextInput
```
field:
  name: First name
  handle: firstName
  type: TextInput
  form:
    all:
      trim: true
      label: First name
  generator:
    entity:
      validator:
        Length:
          min: 2
          max: 255
        NotBlank: ~
    doctrine:
      length: 255
```

### Email

```
field:
  name: Email
  handle: email
  type: Email
  form:
    all:
      label: Email
  generator:
    entity:
      validator:
        Length:
          min: 2
          max: 255
    doctrine:
      length: 255
```

### Slug

```
field:
  name: Slug
  handle: reportSlug
  type: Slug
  generator:
    entity:
      slugFields: [ created|DateTime|Y-m-d h:i:s]
    doctrine:
      length: 255
      unique: true
  form:
    all:
      label: Composit for url segment
      available: false
```

### RichTextArea

```
field:
  name: Text field in report value
  handle: textFieldInReportValue
  type: RichTextArea
  form:
    all:
      trim: true
      label: Text field in report value
  generator:
    entity:
    doctrine:
```

### Number

```
field:
  name: Calculated score value
  handle: calculatedScoreValue
  type: Number
  form:
    all:
      trim: true
      label: Calculated score value
  generator:
    entity:
      validator:
    doctrine:
      scale: 5
```

### Relationship

#### many-to-many

```
field:
  name:  To product
  handle: manyOrganisationToManyProduct
  type: Relationship
  variant: select
  kind: many-to-many
  relationship-type: unidirectional
  to: product
  form:
    all:
      label: To product
```

#### one-to-one inverse side

```
field:
  name: To backoffice
  handle: onePersonToOneBackoffice
  type: Relationship
  variant: select
  kind: one-to-one
# Backoffice owns the foreign key of the relationship
  relationship-type: inverseSide
  to: backoffice
  form:
    all:
      label: To backoffice
```

#### one-to-one owning side

```
field:
  name: To person
  handle: oneBackofficeToOnePerson
  type: Relationship
  variant: select
  kind: one-to-one
# Backoffice owns the foreign key of the relationship
  relationship-type: owningSide
  to: person
  form:
    all:
      label: To person
```

#### many-to-one

```
field:
  name:  To organisation
  handle: manyProjectToOneOrganisation
  type: Relationship
  variant: select
  kind: many-to-one
  to: organisation
  form:
    all:
      label: To organisation
```

#### Field that is present in form, is also validated, but is not generated in a section. 

```
field:
  name: First name
  handle: accountFirstName
  type: TextInput
  form:
    all:
      trim: true
      label: First name
      required: true
      mapped: false
      attr:
        placeholder: Vul de voornaam in voor de deelnemer
      constraints:
        Length:
          min: 2
          max: 255
        NotBlank: ~
  generator:
    entity:
      ignore: true
    doctrine:
      ignore: true
```

## Section configuration files

```
section:
  name: Project
  handle: project
  fields:
    - projectName
    - projectSlug
    - manyProjectToOneOrganisation
    - created
    - updated
  slug: projectSlug
  created: created
  updated: updated
  default: projectName
  namespace: AppBundle
  generator:
    entity:
      projectName:
        NotBlank: ~
```
