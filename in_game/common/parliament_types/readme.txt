#<parliament type key> = {
#	type = country/international_organization
#	potential = { <triggers> }						#scope depends on type (root = country if type = country, root = io if type = international_organization), determines if that type is even visible or not
#	allow = { <triggers> }							#scope depends on type (root = country if type = country, root = io if type = international_organization)
#   locked = { <triggers> }							#scope depends on type (root = country if type = country, root = io if type = international_organization)
#	fallback = { <parliament type keys> }			#optional, ordered; when this type stops being visible or allowed, the first listed type that is visible and allowed is used, otherwise no_parliament
#	modifier = { <country modifiers> }
#	content_priority = <integer>			#orders this entry in the lobby unique content lists, higher first (default 0)
#	content_dlc_priority = <integer>		#orders this entry in the DLC popup only, by absolute value, highest first; negative also highlights it (default 0)
#	content_visible = { type = country trigger = { <country triggers> } }	#lists this entry for any country whose trigger passes, replacing the potential-based matching
#	content_age = <age key>   # informative only; the age this content belongs to when it has no unlock-derived age, e.g. content_age = age_2_renaissance
#}