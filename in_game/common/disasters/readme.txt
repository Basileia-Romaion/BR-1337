# Disasters
#
# custom_description: <string> key for a custom description loc in customizable_localization
# monthly_spawn_chance: script value for how likely the disease is to spawn per month (0..1) (root = country, scope:disaster is the disaster)
# modifier: modifier applied to a country that has this disaster ongoing
# can_start: trigger to see if the disaster can start (root = country, scope:disaster = disaster type)
# can_end: trigger to see if the disaster should end (root = country, scope:disaster = disaster type)
# outcome: repeatable block with name, desc, trigger, immediate and effect (root = country, scope:disaster = disaster type). Mutually exclusive with can_end. Outcomes are walked in declaration order and the first whose trigger passes ends the disaster; names must be unique
# on_start: effect fired when the disaster starts (root = country, scope:disaster = disaster type)
# on_monthly: effect fired each month that the disaster is ongoing (root = country, scope:disaster = disaster type)
# on_end: effect fired when the disaster ends (root = country, scope:disaster = disaster type)
# map_mode: <map mode tag> optional link to the map mode to show while looking at this disaster
# fire_only_once: yes/no - whether or not the disaster can occur multiple times to the same country
# ends_on_regime_change: yes/no - when the owner is annexed by their civil-war winner, end this disaster cleanly on the loser's last tick instead of migrating it onto the new regime. Requires fire_only_once = yes (audited at load)
# on_phase_changed: effect fired during the monthly update, right after on_monthly, when the phase from phases differs from the stored one (root = country, scope:disaster = disaster type)
# Situation kit: a disaster takes the same kit fields as a situation (situation_kit, event_pool, phases, map_modes, quick_actions, running_cost_modifiers, reward, map_color, secondary_map_color, legend_key, tooltip and the kit_ fields), documented in common/situations/readme.txt, with these differences:
#   wherever a situation has root = situation, a disaster has root = owner country and scope:disaster = disaster type
#   map_color, secondary_map_color, legend_key and tooltip: root = location, scope:target = owner country, scope:disaster = disaster type
#   variable names in kit fields read the owner country's variables
#   the host country of kit_rebel, situation_sides_side_portraits and situation_scope_one_involved is the owner; a situation has none, so its war card, left side and one-country scope stay hidden
#   event_pool draws for the owner only, and its fired-events record lasts while the disaster is active
#   the panel file gui/panels/disaster/<key>.gui places situation_kit_panel as the widget named disaster_panel, with blockoverride "situation_panel_datacontext" { datacontext = "[DisasterView.GetKitData]" }, and situation_kit_overview_side_menu_panel for the Overview side menu


# challenges: keyed block of timed goals for the disaster owner, challenges = { <key> = { duration_months fulfilled on_fulfilled on_expired manual_start fire_only_once } } (root = country, scope:disaster = disaster type). for is not allowed. See agent_docs/challenges.md
