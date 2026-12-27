###CK3 rites for referance 
#roman_rite = {
	#name = roman_rite
	#desc = roman_rite_desc
	#founder = k_papal_state
	#faith = christian_faith

	#color = { 0.8 0.8 0.6 }
	#icon = christianity_papal_cross_01
    #tenets = {
        #tenet_communion
    #}

	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_dulia
		#fallback_tenet = tenet_armed_pilgrimages
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_apostolic_succession
		#fallback_tenet = tenet_communal_identity
	#}

	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_is_western_christian_faith
		#doctrine_clerical_marriage_disallowed
		#doctrine_adultery_men_shunned
		#doctrine_homosexuality_shunned
	#}

	## TODO_PAM_DESIGN TIT-72804
	#cultures = { italian roman lombard langobard cisalpine }
#}

#insular_celtic = {
	#name = insular_celtic
	#desc = insular_celtic_desc
	#founder = d_et_armagh
	#faith = christian_faith

	#color = { 0.5 0.5 0.3 }
	#icon = christianity_celtic_cross_03

    #tenets = {
        #tenet_vows_of_poverty
        #tenet_communal_identity
    #}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_confession
		#fallback_tenet = tenet_pastoral_isolation
	#}

	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_pope_blessing
		#special_doctrine_is_western_christian_faith
		#doctrine_pluralism_pluralistic #Mostly to keep them from forcing Catholics out of Britain.
		#doctrine_divorce_approval
		#doctrine_kinslaying_any_dynasty_member_crime #A dramatic crime under medieval Irish law.
		#doctrine_clerical_function_alms_and_pacification
		#doctrine_clerical_succession_spiritual_fixed_appointment
		#doctrine_clerical_marriage_allowed
		#doctrine_funeral_bewailment # Keening
		#doctrine_anointment_permitted
		#doctrine_monasticism_encouraged
	#}

	#localization = {
		##FertilityGod
		#FertilityGodName = insular_celtic_fertility_god_name
		#FertilityGodNamePossessive = insular_celtic_fertility_god_name_possessive
		#FertilityGodSheHe = CHARACTER_SHEHE_SHE
		#FertilityGodHerHis = CHARACTER_HERHIS_HER
		#FertilityGodHerHim = CHARACTER_HERHIM_HER

		##WealthGod
		#WealthGodName = insular_celtic_wealth_god_name
		#WealthGodNamePossessive = insular_celtic_wealth_god_name_possessive
		#WealthGodSheHe = CHARACTER_SHEHE_HE
		#WealthGodHerHis = CHARACTER_HERHIS_HIS
		#WealthGodHerHim = CHARACTER_HERHIM_HIM

		##HouseholdGod
		#HouseholdGodName = insular_celtic_household_god_name
		#HouseholdGodNamePossessive = insular_celtic_household_god_name_possessive
		#HouseholdGodSheHe = CHARACTER_SHEHE_HE
		#HouseholdGodHerHis = CHARACTER_HERHIS_HIS
		#HouseholdGodHerHim = CHARACTER_HERHIM_HIM

		##FateGod
		#FateGodName = insular_celtic_fate_god_name
		#FateGodNamePossessive = insular_celtic_fate_god_name_possessive
		#FateGodSheHe = CHARACTER_SHEHE_HE
		#FateGodHerHis = CHARACTER_HERHIS_HIS
		#FateGodHerHim = CHARACTER_HERHIM_HIM

		##KnowledgeGod
		#KnowledgeGodName = insular_celtic_knowledge_god_name
		#KnowledgeGodNamePossessive = insular_celtic_knowledge_god_name_possessive
		#KnowledgeGodSheHe = CHARACTER_SHEHE_SHE
		#KnowledgeGodHerHis = CHARACTER_HERHIS_HER
		#KnowledgeGodHerHim = CHARACTER_HERHIM_HER

		##WarGod
		#WarGodName = insular_celtic_war_god_name
		#WarGodNamePossessive = insular_celtic_war_god_name_possessive
		#WarGodSheHe = CHARACTER_SHEHE_HE
		#WarGodHerHis = CHARACTER_HERHIS_HIS
		#WarGodHerHim = CHARACTER_HERHIM_HIM

		##TricksterGod
		#TricksterGodName = insular_celtic_trickster_god_name
		#TricksterGodNamePossessive = insular_celtic_trickster_god_name_possessive
		#TricksterGodSheHe = CHARACTER_SHEHE_HE
		#TricksterGodHerHis = CHARACTER_HERHIS_HIS
		#TricksterGodHerHim = CHARACTER_HERHIM_HIM

		##WaterGod
		#WaterGodName = insular_celtic_water_god_name
		#WaterGodNamePossessive = insular_celtic_water_god_name_possessive
		#WaterGodSheHe = CHARACTER_SHEHE_HE
		#WaterGodHerHis = CHARACTER_HERHIS_HIS
		#WaterGodHerHim = CHARACTER_HERHIM_HIM

		##Irish abbey preeminence.
		#HouseOfWorship = insular_celtic_house_of_worship
		#HouseOfWorship2 = insular_celtic_house_of_worship_2
		#HouseOfWorship3 = insular_celtic_house_of_worship_3
		#HouseOfWorshipPlural = insular_celtic_house_of_worship_plural
		#PriestMale = insular_celtic_priest_male
		#PriestMalePlural = insular_celtic_priest_plural_male
		#PriestFemale = insular_celtic_priest_female
		#PriestFemalePlural = insular_celtic_priest_plural_female
		#PriestNeuter = insular_celtic_priest_male
		#PriestNeuterPlural = insular_celtic_priest_plural_male
		#BishopMale = insular_celtic_bishop_male
		#BishopMalePlural = insular_celtic_bishop_plural_male
		#BishopFemale = insular_celtic_bishop_female
		#BishopFemalePlural = insular_celtic_bishop_plural_female
		#BishopNeuter = insular_celtic_bishop_male
		#BishopNeuterPlural = insular_celtic_bishop_plural_male
		#ReligiousHeadName = insular_celtic_religious_head_title
		#ReligiousHeadNameFemale = insular_celtic_religious_head_title_female
		#ReligiousHeadTitleName = insular_celtic_religious_head_title_name
	#}
#}

#mozarabic_church = {
	#name = mozarabic_church
	#desc = mozarabic_church_desc
	#founder = d_et_toledo
	#faith = christian_faith
#
	#color = { 124 255 142 }
	#icon = fp2_mozarabic
#
	#tenets = {
		#tenet_adaptive
		#tenet_communion
		#tenet_communal_identity
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_is_western_christian_faith
		#doctrine_pluralism_pluralistic
		#doctrine_homosexuality_accepted # More used to Andalusian-Muwalladi norms than some Catholic ones.
		#doctrine_deviancy_shunned
		#doctrine_clerical_function_alms_and_pacification
		#doctrine_anointment_permitted
	#}
#}

#ambrosian_rite = { # The rite of the Archdiocese of Milan, in the Augustinian tradition of its founder St. Ambrose
	#name = ambrosian_rite
	#desc = ambrosian_rite_desc
	#founder = d_et_milano
	#faith = christian_faith
#
	#color = { 0.75 0.35 0.3 }
	#icon = christianity_saint_john_cross_05
#
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_anachoresis
		#fallback_tenet = tenet_asceticism
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_original_sin
		#fallback_tenet = tenet_communion
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_divine_liturgy
		#fallback_tenet = tenet_communal_identity
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_is_western_christian_faith
		#doctrine_clerical_marriage_allowed
	#}
#}

#beneventan_rite = { # The Lombard rite of southern Italy, suppressed in favor of the Roman rite from 1058 onwards
	#name = beneventan_rite
	#desc = beneventan_rite_desc
	#founder = d_et_benevento
	#faith = christian_faith
#
	#color = { 0.85 0.65 0.3 }
	#icon = christianity_rounded_cross_01
#
	#tenets = {
		#tenet_communal_identity
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_divine_liturgy
		#fallback_tenet = tenet_communion
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_ora_et_labora
		#fallback_tenet = tenet_ritual_celebrations
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_is_western_christian_faith
		#doctrine_clerical_marriage_disallowed
		#doctrine_monasticism_encouraged
	#}
#}

#carolingian_christianity = { #Could be also called Merovingian/ Frankish Christianity
	#name = carolingian_christianity
	#desc = carolingian_christianity_desc
	#founder = d_et_reims
	#faith = christian_faith
#
	#color = { 0.7 0.7 0.85 }
	#icon = christianity_carolingian_cross_04
#
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_acts_of_apostles
		#fallback_tenet = tenet_communion
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_dulia
		#fallback_tenet = tenet_communal_identity
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_ora_et_labora
		#fallback_tenet = tenet_unrelenting_faith
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#doctrine_spiritual_head
		#special_doctrine_is_western_christian_faith
		#doctrine_clerical_marriage_disallowed
	#}
#}

#byzantine_rite = {
	#name = byzantine_rite
	#desc = byzantine_rite_desc
	#founder = d_et_constantinople
	#faith = christian_faith
#
	#color = { 0.7 0 0.5 }
	#icon = christianity_byzantine_cross_05
#
	#tenets = {
		#tenet_pentarchy
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_celestial_hierarchy
		#fallback_tenet = tenet_communion
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_divine_liturgy
		#fallback_tenet = tenet_communal_identity
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_is_eastern_christian_faith
		#doctrine_clerical_marriage_disallowed
	#}
#}

#georgian_rite = {
	#name = georgian_rite
	#desc = georgian_rite_desc
	#founder = d_et_kartli
	#faith = christian_faith
#
	#color = { 0.15 0.55 0.6 }
	#icon = christianity_bolnisi_cross_01
#
	#tenets = {
		#tenet_communal_identity
		#tenet_asceticism
		#tenet_sanctity_of_nature
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
	   #special_doctrine_is_eastern_christian_faith
	   #doctrine_clerical_marriage_disallowed
	   #doctrine_adultery_women_shunned
	   #doctrine_divorce_allowed
	#}
#}

#slavic_rite = { # The result of the mission of Saints Cyril and Methodius, created mid-game on 867, should be based on the ecclesiastical title of Kyiv's region
	#name = slavic_rite
	#desc = slavic_rite_desc
	#faith = christian_faith
#
	#color = { 0.45 0.2 0.75 }
	#icon = christianity_orthodox_cross_02
#
	#tenets = {
		#tenet_adaptive
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_dulia
		#fallback_tenet = tenet_asceticism
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_anachoresis
		#fallback_tenet = tenet_communal_identity
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#special_doctrine_is_eastern_christian_faith
		#doctrine_clerical_marriage_allowed
	#}
#}

#coptic_rite = {
	#name = coptic_rite
	#desc = coptic_rite_desc
	#founder = d_et_alexandria
	#faith = miaphysitism
#
	#color = { 210 235 87 }
	#icon = armenian
#
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_miaphysitism
		#fallback_tenet = tenet_asceticism
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_love_thy_neighbour # to showcase their loyalty to their Muslim rulers
		#fallback_tenet = tenet_communal_identity
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_holy_myron
		#fallback_tenet = tenet_ritual_celebrations
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#doctrine_pluralism_pluralistic
		#doctrine_monasticism_encouraged
	#}
#
	## Utilizes the 'East Christian' Saints, shared by Coptics and Armenians
	#localization = {
		##HealthGod
		#HealthGodName = east_christian_health_god_name
		#HealthGodNamePossessive = east_christian_health_god_name_possessive
		#HealthGodSheHe = CHARACTER_SHEHE_HE
		#HealthGodHerHis = CHARACTER_HERHIS_HIS
		#HealthGodHerHim = CHARACTER_HERHIM_HIM
#
		##FertilityGod
		#FertilityGodName = east_christian_fertility_god_name
		#FertilityGodNamePossessive = east_christian_fertility_god_name_possessive
		#FertilityGodSheHe = CHARACTER_SHEHE_SHE
		#FertilityGodHerHis = CHARACTER_HERHIS_HER
		#FertilityGodHerHim = CHARACTER_HERHIM_HER
#
		##WealthGod
		#WealthGodName = east_christian_wealth_god_name
		#WealthGodNamePossessive = east_christian_wealth_god_name_possessive
		#WealthGodSheHe = CHARACTER_SHEHE_HE
		#WealthGodHerHis = CHARACTER_HERHIS_HIS
		#WealthGodHerHim = CHARACTER_HERHIM_HIM
#
		##HouseholdGod
		#HouseholdGodName = east_christian_household_god_name
		#HouseholdGodNamePossessive = east_christian_household_god_name_possessive
		#HouseholdGodSheHe = CHARACTER_SHEHE_HE
		#HouseholdGodHerHis = CHARACTER_HERHIS_HIS
		#HouseholdGodHerHim = CHARACTER_HERHIM_HIM
#
		##KnowledgeGod
		#KnowledgeGodName = east_christian_knowledge_god_name
		#KnowledgeGodNamePossessive = east_christian_knowledge_god_name_possessive
		#KnowledgeGodSheHe = CHARACTER_SHEHE_HE
		#KnowledgeGodHerHis = CHARACTER_HERHIS_HIS
		#KnowledgeGodHerHim = CHARACTER_HERHIM_HIM
#
		##WarGod
		#WarGodName = east_christian_war_god_name
		#WarGodNamePossessive = east_christian_war_god_name_possessive
		#WarGodSheHe = CHARACTER_SHEHE_HE
		#WarGodHerHis = CHARACTER_HERHIS_HIS
		#WarGodHerHim = CHARACTER_HERHIM_HIM
#
		##Popes despite lacking rank
		#ReligiousHeadName = coptic_religious_head_title
		#ReligiousHeadNameFemale = coptic_religious_head_title_female
		#ReligiousHeadTitleName = coptic_religious_head_title_name
	#}
#}

#antiochian_rite = {
	#name = antiochian_rite
	#desc = antiochian_rite_desc
	#founder = d_et_antioch
	#faith = miaphysitism
#
	#color = { 0.6 0 0.5 }
	#icon = christianity_maronite_cross_04
#
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_miaphysitism
		#fallback_tenet = tenet_asceticism
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_celestial_hierarchy # to showcase their loyalty to their Muslim rulers
		#fallback_tenet = tenet_communal_identity
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		##Myron consecration is a distinctive Syriac Orthodox practice
		#tenet = tenet_holy_myron 
		#fallback_tenet = tenet_adaptive
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#doctrine_clerical_marriage_allowed
	#}
#}

#ethiopian_rite = {
	#name = ethiopian_rite
	#desc = ethiopian_rite_desc
	#founder = d_et_axum
	#faith = miaphysitism
#
	#color = { 0.9 0.2 0.5 }
	#icon = christianity_ansata_cross_05
#
	#tenets = {
		#tenet_asceticism
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_miaphysitism
		#fallback_tenet = tenet_communal_identity
	#}
	## The Meron and its consecration by the Abuna are a distinctively Ethiopian tradition.
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_holy_myron
		#fallback_tenet = tenet_ritual_celebrations
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#doctrine_pluralism_pluralistic
		#doctrine_monasticism_encouraged
	#}
#}

#armenian_rite = {
	#name = armenian_rite
	#desc = armenian_rite_desc
	#icon = christianity_armenian
	#founder = d_et_armenia
	#faith = armenian_apostolic
#
	#color = { 0.8 0.4 0.1 }
#
	#tenets = {
		#tenet_communal_identity
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_khachkar
		#fallback_tenet = tenet_communion
	#}
	#tenet_selection_pair = {
		#requires_dlc_flag = by_god_alone
		#tenet = tenet_miaphysitism
		#fallback_tenet = tenet_asceticism
	#}
#
	#doctrines = {
		#doctrine_diet_unrestricted
		#doctrine_alcohol_permitted
		#doctrine_clerical_marriage_allowed
	#}
#
	## Utilizes the 'East Christian' Saints, shared by Coptics and Armenians
	#localization = {
		##HealthGod
		#HealthGodName = east_christian_health_god_name
		#HealthGodNamePossessive = east_christian_health_god_name_possessive
		#HealthGodSheHe = CHARACTER_SHEHE_HE
		#HealthGodHerHis = CHARACTER_HERHIS_HIS
		#HealthGodHerHim = CHARACTER_HERHIM_HIM
#
		##FertilityGod
		#FertilityGodName = east_christian_fertility_god_name
		#FertilityGodNamePossessive = east_christian_fertility_god_name_possessive
		#FertilityGodSheHe = CHARACTER_SHEHE_SHE
		#FertilityGodHerHis = CHARACTER_HERHIS_HER
		#FertilityGodHerHim = CHARACTER_HERHIM_HER
#
		##WealthGod
		#WealthGodName = east_christian_wealth_god_name
		#WealthGodNamePossessive = east_christian_wealth_god_name_possessive
		#WealthGodSheHe = CHARACTER_SHEHE_HE
		#WealthGodHerHis = CHARACTER_HERHIS_HIS
		#WealthGodHerHim = CHARACTER_HERHIM_HIM
#
		##HouseholdGod
		#HouseholdGodName = east_christian_household_god_name
		#HouseholdGodNamePossessive = east_christian_household_god_name_possessive
		#HouseholdGodSheHe = CHARACTER_SHEHE_HE
		#HouseholdGodHerHis = CHARACTER_HERHIS_HIS
		#HouseholdGodHerHim = CHARACTER_HERHIM_HIM
#
		##KnowledgeGod
		#KnowledgeGodName = east_christian_knowledge_god_name
		#KnowledgeGodNamePossessive = east_christian_knowledge_god_name_possessive
		#KnowledgeGodSheHe = CHARACTER_SHEHE_HE
		#KnowledgeGodHerHis = CHARACTER_HERHIS_HIS
		#KnowledgeGodHerHim = CHARACTER_HERHIM_HIM
#
		##WarGod
		#WarGodName = east_christian_war_god_name
		#WarGodNamePossessive = east_christian_war_god_name_possessive
		#WarGodSheHe = CHARACTER_SHEHE_HE
		#WarGodHerHis = CHARACTER_HERHIS_HIS
		#WarGodHerHim = CHARACTER_HERHIM_HIM
#
		##Catholicoi instead of Popes
		#ReligiousHeadName = apostolic_religious_head_title
		#ReligiousHeadNameFemale = apostolic_religious_head_title
		#ReligiousHeadTitleName = apostolic_religious_head_title_name
	#}
#}

