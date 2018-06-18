This page gives more detailed info about the [default export options](https://haaxor1689.github.io/PortfolioBuilder/#export) and [custom export transformations](https://haaxor1689.github.io/PortfolioBuilder/#customization)

## XML Export

After selecting this option, builder form will be validated using either default or custom provided schema. If the form validates, an XML file is generated and downloaded.

## Default export transformations

When using default provided export transformation ([HTML5 page](https://github.com/Haaxor1689/PortfolioBuilder/blob/master/transformations/webTransform.xsl) or [Markdown](https://github.com/Haaxor1689/PortfolioBuilder/blob/master/transformations/mdTransform.xsl)), form is first validated, javascript XMLDocument is generated from builder form and then transformed by one of the transformations. 

## Using custom transformations

You can use custom XSL Transformation file to export builder form. When using custom schema for the form builder, default export options won't account for any new fields and sections, therefore you can provide your own.