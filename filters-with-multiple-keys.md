```xml
    <GLOBALS>
      <INSTANCE ID="_TimeSeries" dmtype="cube:SparseCube">
        <ATTRIBUTE dmrole="cube:SparseCube.data">
          <COLLECTION>
            <JOIN tableref="Results" dmref="_cube1_data">
                <FILTER ref="col1" value="12"/>
                <FILTER ref="col2" value="GFilter"/>
            </JOIN>
          </COLLECTION>
        </ATTRIBUTE>
      </INSTANCE>
    </GLOBALS>
    <TEMPLATES tableref="Results">
      <INSTANCE dmtype="cube:NDPoint" ID="_cube1_data">
	...
      </INSTANCE>
    </TEMPLATES>
```

* ref == foreign key (column in target table)
* value == primary key ( hard-coded value )
