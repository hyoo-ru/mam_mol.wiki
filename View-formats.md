Comparison of component description formats. We use `view.tree` because it is compact and powerful.

# view.tree

```tree
$mol_app_users $mol_view
	sub /
		<= Filter $mol_string
			hint \Search users on GitHub
			value?val <=> filter_query?val \
		<= Body $mol_scroll
			sub <= body /
				<= List $mol_list
					rows <= user_rows /
		<= Controls $mol_row
			sub /
				<= Reload $mol_button_minor
					sub /
						\Reload
					event_click?val <=> event_reload?val null
				<= Add $mol_button_minor
					enabled <= loaded false 
					sub /
						\Add
					event_click?val <=> event_add?val null
				<= Save $mol_button_major
					enabled <= changed false 
					sub /
						\Save
					event_click?val <=> event_save?val null
				<= Message $mol_view
					sub /
						<= save_result \

$mol_app_users_item $mol_row
	sub /
		<= Titler $mol_string
			value?val <=> title?val \
		<= Drop $mol_button_minor
			sub /
				\Drop
			event_click?val <=> event_drop?val null
```

# view.xml

```xml
<defs:defs xmlns:defs="mol_defs"  xmlns:def="mol_def" xmlns:prop="mol_prop" xmlns="mol_arg">
	
	<def:mol_app_users extends="mol_view">
		<prop:sub>
			
			<prop:Filter extends="mol_string">
				<hint>Search users on GitHub</hint>
				<value way="two">
					<prop:searchQuery string="" />
				</value>
			</prop:Filter>
			
			<prop:Body extends="mol_scoll">
				<sub>
					<prop:body>
						<prop:List extends="mol_list">
							<rows>
								<prop:user_rows />
							</rows>
						</prop:List>
					</prop:body>
				</sub>
			</prop:Body>
			
			<prop:Controls extends="mol_row">
				<sub>
					
					<prop:Reload extends="mol_button_minor">
						<sub>Reload</sub>
						<event_click way="bidi">
							<prop:event_reload value="null" />
						</event_click>
					</prop:Reload>

					<prop:Add extends="mol_button_minor">
						<sub>Add</sub>
						<enabled>
							<prop:loaded value="false" />
						</enabled>
						<event_click way="bidi">
							<prop:event_add value="null" />
						</event_click>
					</prop:Add>

					<prop:Save extends="mol_button_major">
						<sub>Save</sub>
						<enabled>
							<prop:changed value="false" />
						</enabled>
						<event_click way="two">
							<prop:event_save value="null" />
						</event_click>
					</prop:Save>
					
					<prop:Message extends="mol_view">
						<sub>
							<prop:save_result string="" />
						</sub>
					</prop:Message>

				</sub>
			</prop:Controls>
			
		</prop:sub>
	</def:mol_app_users>
	
	<def:mol_app_users_item extends="mol_row">
		<sub>
			
			<prop:Title extends="mol_string">
				<value way="bidi">
					<prop:title string="" />
				</value>
			</prop:Title>
			
			<prop:Drop extends="mol_button_minor">
				<sub>Drop</sub>
				<event_click way="bidi">
					<prop:event_drop value="null" />
				</event_click>
			</prop:Drop>
			
		</sub>
	</def:mol_app_users_item>

</defs:defs>
```

# view.json

```json
{
	"mol_app_users": {
		"_extends": "mol_view",
		"sub": [
			{
				"_prop": "Filter",
				"_extends": "mol_string",
				"hint": "Search users on GitHub",
				"value": {
					"_prop": "search_query",
					"_value": "",
					"_way": 'bidi'
				}
			},
			{
				"_prop": "Body",
				"_extends": "mol_scroll",
				"sub": {
					"_prop": "body",
					"_value": [
						{
							"_prop": "List",
							"_extends": "mol_list",
							"rows": {
								"_prop": "user_rows",
								"_value": []
							}
						}
					]
				}
			},
			{
				"_prop": "Controls",
				"_extends": "mol_row",
				"sub": [
					{
						"_prop": "Reload",
						"_extends": "mol_button_minor",
						"sub": [
							"Reload"
						],
						"event_click": {
							"_prop": "event_reload",
							"_value": null,
							"_way": 'bidi'
						}
					},
					{
						"_prop": "Add",
						"_extends": "mol_button_minor",
						"sub": [
							"Add"
						],
						"enabled": {
							"_prop": "loaded",
							"_value": false
						},
						"event_click": {
							"_prop": "event_add",
							"_value": null,
							"_way": 'bidi'
						}
					},
					{
						"_prop": "Save",
						"_extends": "mol_button_major",
						"sub": [
							"Save"
						],
						"enabled": {
							"_prop": "changed",
							"_value": false
						},
						"event_click": {
							"_prop": "event_save",
							"_value": null,
							"_way": 'bidi'
						}
					},
					{
						"_prop": "Message",
						"_extends": "mol_view",
						"sub": [
							{
								"_prop": "save_result",
								"_value": ""
							}
						]
					}
				]
			}
		]
	},
	"mol_app_users_item": {
		"_extends": "mol_row",
		"sub": [
			{
				"_prop": "Title",
				"_extends": "mol_string",
				"value": {
					"_prop": "title",
					"_value": "",
					"_way": 'bidi'
				}
			},
			{
				"_prop": "Drop",
				"_extends": "mol_button_minor",
				"sub": [ "Drop" ] ,
				"event_click": {
					"_prop": "event_drop",
					"_value": null,
					"_way": 'bidi'
				}
			}
		]
	}
}
```