# What makes a component a component?

Each component is stored by default within the sm/managers/data subdirectory, but this directory could also be put to a different location. They have their own subdirectory with a defined directory structure. The individual files will be described further down.

![Directory structure for components](https://raw.githubusercontent.com/icclab/disco/gh-pages/public/pictures/component_directory_structure.png)

# How does the composing part of DISCO work?

The data stream through all of DISCO is based on XML. After determining which components have to be used for the end result, DISCO iterates over each of these components and appends the freshly composed part to the global output. The data is passed from one component to the next as a regular string; the properties that each component can provide and consume are embedded in the XML data structure. (see below)

![Data flow between components](https://raw.githubusercontent.com/icclab/disco/gh-pages/public/pictures/dataflow.png)

# How is a component described?

As shown in the picture on top, each component is located within a directory of its own name. There is always at least one file within that directory, the XML file with the component's name as well. In this case, the component is not dynamic: it can only provide a static string for the global output. That doesn't mean that a static component is not "powerful": Zeppelin or Jupyter for example are static components!

If however a dynamic entity has to be included into the deploying string, another file is needed within that directory: an XSLT file (ending .xsl) with runnable [XSLT 1.0](https://en.wikipedia.org/wiki/XSLT) code in it.

The following listing shows Hadoop's deployment files, first of all the **XML file** and after that the XSLT file:
```
<?xml version="1.0" encoding="UTF-8" ?>
<discocomponent>
    <properties>
        <property name="staticoutput" value="false" />
	<property name="outputtype" value="replace" />
    </properties>

	<dependencies>
		<dependency name="heat" state="start">
			<variable name="slavecount" />
			<variable name="mastername" />
			<variable name="slavename" />
		</dependency>
		<dependency name="shell" state="start" />
	</dependencies>

	<functions>
		<file path="hadoopfunctions.py" />
	</functions>

	<globaloutput />

	<output />

	<hadoopstart><![CDATA[
...
]]></hadoopstart>
	<hadoopend><![CDATA[EOF
...
]]>
</hadoopend>
</discocomponent>
```

First of all, let's dissect the XML file before proceeding to the XSLT part. Each XML file needs the top level element `/discocomponent`. Within `/discocomponent/properties` are the properties which can be forwarded to other components ("saved variables"), but which are also relevant for the current deployment. E.g. `/discocomponent/properties/property[@name='staticoutput']`'s attribute `value` has to be set to true or false which tells DISCO whether the component is static (`true`) or dynamic (`false`). In former case, the entire string from `/discocomponent/output` will be taken as is and set as component output. In the latter case, the XSLT file will be parsed and executed automatically. But also in that case, in the end, the same `/discocomponent/output` string will be taken as component output so it is advisable to copy the entire content of the XML file first before proceeding to output composition.

The second property, `/discocomponent/properties/property[@name='outputtype']` tells DISCO whether to replace the entire global output up to that point with the newly generated component's output (`@value='replace'`) or just to append the component's output to the existing output (`@value='append'`). Obviously, for a static output, there would be not much sense in replacing the entire output with its own component output so special care should be taken with this property.

At this point, the `/discocomponent/globaloutput` tag shall be mentioned: before processing the new component, DISCO inserts the current global output into that same tag as a string. The component can modify it (e.g. replace variables, insert tabs for indentation, ...).

`/discocomponent/dependencies` defines which other components this component needs in order to function properly. Each component has to be defined with its name and required state as attributes. If specific variables are needed from that component, they can be defined as `variable` tags with the variable's name as attribute `name`. They will be inserted by DISCO into the same tags (NOTE: not as an attribute!) and can be used for deployment.

Another note about dependencies: they can be tied to a specific state the component is in. Let's take a dependency from the shell component:

```
    <dependencies state="end">
        <dependency name="shell" state="start" />
    </dependencies>
```

There is an attribute `state` within the `dependencies` tag. That means that this dependency will only be taken into account when the current component is in the `end` state. In this current situation, the component depends on itself, but in a different state.

The `/discocomponent/functions` part can contain defined files with Python functions for calling from within XSLT. (more about that later) Each file has to be located within the same directory and the file name has to be set as attribute `path`.

`/discocomponent/output` is the final string which will be deployed. As it has been mentioned a couple of times above, it is only listed for completeness' sake.

The remaining tags (`hadoopstart`, `hadoopend`) are only relevant for the XSLT engine in the following part and can have an arbitrary name.

This takes us to the dynamic part of deployment, the **XSLT file**:
```
<xsl:stylesheet version="1.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:hadoop="hadoop.xsl">

<!-- copy XML file to new output -->
    <xsl:template match="@*|node()">
        <xsl:copy>
            <xsl:apply-templates select="@*|node()"/>
        </xsl:copy>
    </xsl:template>
<!-- copy finished -->

    <xsl:template name="slavesfile">
        ...
    </xsl:template>

    <xsl:template match="/discocomponent/output">
        <xsl:copy>
            <xsl:value-of select="/discocomponent/globaloutput/text()" />
            <xsl:value-of select="/discocomponent/hadoopstart/text()" />
            <xsl:call-template name="slavesfile" />
            <xsl:value-of select="/discocomponent/hadoopend/text()" />
        </xsl:copy>
    </xsl:template>
</xsl:stylesheet>
```

As mentioned before, the final output of the component is always taken from the content of `/discocomponent/output`. Additionally, the output of the XSLT transformation will be saved as new XML file within the DISCO engine. (not on the filesystem though) This means that each property which shall be provided by the component for other components to access has to be in the same XML structure as before. The first part of the XSLT file takes care of exactly this: it just copies each part of the XML file to the new output.

Then, the actual composition can start. As the output is always located within `/discocomponent/output`, the easiest way is to match that tag within XSLT and create the final output dynamically within that part. This is the last section of the XSLT file above. In between can be defined function templates such as `slavesfile` in this case which will compose the dynamic part of the output. In this current case, the global output, the hadoopstart and the hadoopend contents are taken and in between, the template function `slavesfile` is called in order to create a list of the salves where Hadoop shall be deployed. (the template's content has been avoided for keeping this listing simple)

One last part in this introduction is about the **Python functions** which can take dynamic creation to a whole new level. As Hadoop doesn't have any defined functions (the example above was a mockup), the file `shellfunctions.py` is presented here:

```
def indentshell(context,allcontent):
    allcontent = str(allcontent)
    # do something with allcontent string
    # in this case, the string between <shell></shell> tags was indented
    return allcontent # string
```

The first parameter of a function always has to be the context. After that come the parameters given within the XSLT statement. First of all, the namespace has to be made known within the XSLT file:

```
<xsl:stylesheet version="1.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:shell="shell.xsl">
```

The name of the declaration file is always `<componentname>.xsl`
 and the namespace's name is the component's name, denoted by `xmlns:<componentname>`. The call within the XSLT code is as follows:

```
<xsl:value-of select="shell:indentshell(/some/path/to/a/tag/text())" />
```
For further reference about XSLT parsing, please refer to [lxml.de](http://lxml.de/), the library's website.