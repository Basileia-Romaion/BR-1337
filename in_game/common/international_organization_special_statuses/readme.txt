#<tag> = {
#	priority = int; which special status is more important for gui lists; higher is better; default 1; 0 makes it equal to regular membership
#	can_bestow_trigger = trigger to test if a country can have this status (root = country, scope:recipient = organization, scope:source = special status)
#	auto_bestowal_trigger = trigger to test if a country should automatically gain this status (root = country, scope:recipient = organization, scope:source = special status)
#	auto_rescind_trigger = trigger to test if a country should automatically lose this status (root = country, scope:recipient = organization, scope:source = special status)
#	max_countries = <script value> maximum number of countries that can have this status, (root = international organization, scope:source = special status)
#	on_bestowed_effect = effect when the status is set on a country (root = country, scope:recipient = organization, scope:source = special status)
#	on_rescinded_effect = effect when the status is removed from a country (root = country, scope:recipient = organization, scope:source = special status)
#	modifier = modifier applied to countries with this status
#	leader_modifier = modifier applied to the leader, multiplied by the number of countries with this status
#	map_color = scripted color on the map (root = country, scope:recipient = organization)
#   special_status_power = <script value> the political power this group of special status countries have, relevant for io parliament issues (root = country, scope:recipient = organization, scope:source = special status)
#	leader = yes/no (default no), a leader status: the leader's special status power includes it
#	elector = yes/no (default no), holders are added to the organization's electors
#	can_be_invited = yes/no (default yes), the status is offered in the invite interface
#	fixed_country_rank = <country_rank> holders behave as if they had this rank (name, titles, modifiers) while keeping their own rank underneath, which returns when the status is lost
#	modifiers_from_country_rank = <country_rank> holders get this rank's modifiers instead of the ones from their rank; takes precedence over fixed_country_rank
#	if several held statuses set the same field, the one with the highest rank level is used
#}