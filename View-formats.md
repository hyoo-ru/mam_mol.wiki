Comparison of component description formats. We use `view.tree` because it is compact and powerful.

# view.tree

```tree
$mol_app_users $mol_viewer childs /
	< filter $mol_stringer
		hint =Search users on GitHub
		value > searchQuery =
	< bodier $mol_scroller childs < body / < lister $mol_lister rows < userRows /
	< controller $mol_rower childs /
		< reloader $mol_clicker_minor
			childs / =Reload
			eventClick > eventReload null
		< adder $mol_clicker_minor
			enabled < loaded false 
			childs / =Add
			eventClick > eventAdd null
		< saver $mol_clicker_major
			enabled < changed false 
			childs / =Save
			eventClick > eventSave null
		< messager $mol_viewer childs / < saverResult =

$mol_app_users_item $mol_rower childs /
	< titler $mol_stringer value > title =
	< dropper $mol_clicker_minor
		childs / =Drop
		eventClick > eventDrop null
```

# view.xml

```xml
<defs:defs xmlns:defs="mol_defs"  xmlns:def="mol_def" xmlns:prop="mol_prop" xmlns="mol_arg">
	
	<def:mol_app_users extends="mol_viewer">
		<prop:childs>
			
			<prop:filter extends="mol_stringer">
				<hint>Search users on GitHub</hint>
				<value way="two">
					<prop:searchQuery string="" />
				</value>
			</prop:filter>
			
			<prop:bodier extends="mol_scoller">
				<childs>
					<prop:body>
						<prop:lister extends="mol_lister">
							<rows>
								<prop:userRows />
							</rows>
						</prop:lister>
					</prop:body>
				</childs>
			</prop:bodier>
			
			<prop:controller extends="mol_rower">
				<childs>
					
					<prop:reloader extends="mol_clicker_minor">
						<childs>Reload</childs>
						<eventClick way="two">
							<prop:eventReload value="null"/>
						</eventClick>
					</prop:reloader>

					<prop:adder extends="mol_clicker_minor">
						<childs>Add</childs>
						<enabled>
							<prop:loaded value="false" />
						</enabled>
						<eventClick way="two">
							<prop:eventAdd value="null"/>
						</eventClick>
					</prop:adder>

					<prop:saver extends="mol_clicker_major">
						<childs>Save</childs>
						<enabled>
							<prop:changed value="false" />
						</enabled>
						<eventClick way="two">
							<prop:eventSave value="null"/>
						</eventClick>
					</prop:saver>
					
					<prop:messager extends="mol_viewer">
						<childs>
							<prop:saverResult string=""/>
						</childs>
					</prop:messager>

				</childs>
			</prop:controller>
			
		</prop:childs>
	</def:mol_app_users>
	
	<def:mol_app_users_item extends="mol_rower">
		<childs>
			
			<prop:titler extends="mol_stringer">
				<value way="two">
					<prop:title string="" />
				</value>
			</prop:titler>
			
			<prop:dropper extends="mol_clicker_minor">
				<childs>Drop</childs>
				<eventClick way="two">
					<prop:eventDrop value="null"/>
				</eventClick>
			</prop:dropper>
			
		</childs>
	</def:mol_app_users_item>

</defs:defs>
```

# view.json

```json
{
	"$mol_app_users": {
		"_extends": "$mol_viewer",
		"childs": [
			{
				"_prop": "filter",
				"_extends": "mol_stringer",
				"hint": "Search users on GitHub",
				"value": {
					"_prop": "searchQuery",
					"_value": "",
					"_way": 2
				}
			},
			{
				"_prop": "bodier",
				"_extends": "mol_scroller",
				"childs": {
					"_prop": "body",
					"_value": [
						{
							"_prop": "lister",
							"_extends": "mol_lister",
							"rows": {
								"_prop": "userRows",
								"_value": []
							}
						}
					]
				}
			},
			{
				"_prop": "controller",
				"_extends": "mol_rower",
				"childs": [
					{
						"_prop": "reloader",
						"_extends": "mol_clicker_minor",
						"childs": [
							"Reload"
						],
						"eventClick": {
							"_prop": "eventReload",
							"_value": null,
							"_way": 2
						}
					},
					{
						"_prop": "adder",
						"_extends": "mol_clicker_minor",
						"childs": [
							"Add"
						],
						"enabled": {
							"_prop": "loaded",
							"_value": false
						},
						"eventClick": {
							"_prop": "eventAdd",
							"_value": null,
							"_way": 2
						}
					},
					{
						"_prop": "saver",
						"_extends": "mol_clicker_major",
						"childs": [
							"Save"
						],
						"enabled": {
							"_prop": "changed",
							"_value": false
						},
						"eventClick": {
							"_prop": "eventSave",
							"_value": null,
							"_way": 2
						}
					},
					{
						"_prop": "messager",
						"_extends": "mol_viewer",
						"childs": [
							{
								"_prop": "saverResult",
								"_value": ""
							}
						]
					}
				]
			}
		]
	},
	"mol_app_users_item": {
		"_extends": "mol_rower",
		"childs": [
			{
				"_prop": "titler",
				"_extends": "mol_stringer",
				"value": {
					"_prop": "title",
					"_value": "",
					"_way": 2
				}
			},
			{
				"_prop": "dropper",
				"_extends": "mol_clicker_minor",
				"childs": [ "Drop" ] ,
				"eventClick": {
					"_prop": "eventDrop",
					"_value": null,
					"_way": 2
				}
			}
		]
	}
}
```