# Customizing portfolio schema

Here you can find info on how to customize portfolio schema to be used as custom schema source in app's pipeline.

## Default Schema

- Source: [here](https://github.com/Haaxor1689/PortfolioBuilder/blob/master/portfolioSchema.xsd)

## Limitations

Because of that the schema used for portfolio XML validation is also used as a source for transformation that generates [builder form](https://haaxor1689.github.io/PortfolioBuilder/#builder) on the website, there are some limitations and rules you should follow.

- **xs:element** and **xs:attribute names** are the exact names as form **labels**
- **Only xs:sequence** is supported as contents of `xs:complexType`
- To create **sections** containing more fields use `xs:element` with `ref` attribute
- To create **form fields** use `xs:element` with `name` and `type` attributes
- **Attributes** are looked up from `xs:attribute` of custom `xs:complexType` by matching `type`
- Fields are marked as **required** if their schema xs:element declaration contains **minOccurs="0"**
- Attribute fields are marked as **required** if their schema xs:attribute declaration contains **use="required"**
- Fields are marked as **template** if their xs:element declaration contains **maxOccurs="unbound"**
    - **template** fields get *Add* and *Remove* buttons managing multiple entries
- You can customize field validation requirements based of it's **type attribute**. Rules:
    - **email-address-type** is a custom `xs:complexType` that on XML validation requires string that matches simple email regex and in form is represented by and `input` with attribute `type="email"`
    - **xs:gYear** and **xs:gYearMonth** specifie pattern requirement on form validation, matching the corresponding type's format
    - **xs:string** is represented by `textarea` input field and should be used for longer texts
    - **default** field representation is a `input` element with attribute `type="text"`. This rule is also used for all shorter texts that should have type **xs:token**

## Form transformation

Source: [here](https://github.com/Haaxor1689/PortfolioBuilder/blob/master/transformations/formTransform.xsl)

## Providing custom schema

You can supply your own schema in [customization section](https://haaxor1689.github.io/PortfolioBuilder/#customization). After choosing a file, select **Upload custom schema** to rebuilt the form with your modifications. From this moment all [imported XML's and before any export transformation](https://github.com/Haaxor1689/PortfolioBuilder/wiki/Exporting), both XML import and form export will be validated using this schema you provided.