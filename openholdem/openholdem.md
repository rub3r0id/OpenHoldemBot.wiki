# Table of contents

* [Introduction](#introduction)
* [The software](#the-software)
* [Table maps](#table-maps)
* [The bot-logic](#the-bot-logic)
* [User-dll](#user-dll)
* [Openholdem extensions](#openholdem-extensions)
* [Real-money botting](#real-money-botting)
* [Various topics](#various-topics)

<br>

# Contents
## Introduction
* ### About OpenHoldem
	* #### [Thank you to all volunteers!](chapters/thanks/thanks)
	* #### [What is openholdem](openholdem/chapters/introduction/whatisopenholdem)
	* #### [What openholdem is not](openholdem/chapters/introduction/whatopenholdemisnot)
	* #### [Winholdem heritage](openholdem/chapters/introduction/winholdemheritage)
	* #### [A (few) word(s) of caution](openholdem/chapters/introduction/caution)
	* #### [Openholdem references](openholdem/chapters/introduction/openholdemreferences)
* ### How OpenHoldem works
	* #### [Connecting to a table](openholdem/chapters/how_oh_works/connecting_to_a_table)
	* #### [The heartbeat-cycle](openholdem/chapters/how_oh_works/heartbeat_cycle)
	* #### [The bot-logic (oh-script)](openholdem/chapters/how_oh_works/bot_logic_oh_script)
	* #### [The bot-logic (openppl)](openholdem/chapters/how_oh_works/bot_logic_openppl)
	* #### [Backup actions](openholdem/chapters/how_oh_works/backup_actions)
	* #### [Gecko, our default bot](openholdem/chapters/how_oh_works/gecko_our_default_bot)
	* #### [Hopper functions](openholdem/chapters/how_oh_works/hopper_functions)
	* #### [Log-files](openholdem/chapters/how_oh_works/log_files)
	* #### [Favourite failures](openholdem/chapters/favourite_failures/favourite_failures)
* ### Installation and setup
	* #### [Choosing an operating system](openholdem/chapters/installation/choosinganoperatingsystem)
	* #### [Configuring the operating system](openholdem/chapters/installation/configuringtheoperatingsystem)
	* #### [Installing the software](openholdem/chapters/installation/installingthesoftware)
	* #### [Openholdem directory](openholdem/chapters/installation/openholdemdirectory)
	* #### [Finding a table map](openholdem/chapters/installation/findingatablemap)
	* #### [Uninstallation](openholdem/chapters/installation/uninstallation)
* ### License: gpl v3
	* #### [License: gpl v3](openholdem/chapters/license_gpl_v3/LICENSE)
	* #### [Frequently asked questions about the gnu licenses](https://www.gnu.org/licenses/gpl-faq.html)
<br>

## The software
* ### Gui
	* #### [Main menu](openholdem/chapters/gui/main_menu)
	* #### [Toolbars](openholdem/chapters/gui/toolbars)
	* #### [Table display](openholdem/chapters/gui/tabledisplay)
	* #### [Statusbar](openholdem/chapters/gui/statusbar)
* ### [Preferences](openholdem/chapters/preferences/preferences_title)
	* #### [Autoconnector](openholdem/chapters/preferences/autoconnector)
	* #### [Autoplayer](openholdem/chapters/preferences/autoplayer)
	* #### [Chat](openholdem/chapters/preferences/chat)
	* #### [Configuration checks](openholdem/chapters/preferences/configuration_checks)
	* #### [Debugging](openholdem/chapters/preferences/debug)
	* #### [Dll extension](openholdem/chapters/preferences/dllextension)
	* #### [Gui](openholdem/chapters/preferences/gui)
	* #### [Hand history generator](openholdem/chapters/preferences/handhistory_generator)
	* #### [Logging](openholdem/chapters/preferences/logging)
	* #### [Pokertracker v4](openholdem/chapters/preferences/pokertracker)
	* #### [Popup blocker](openholdem/chapters/preferences/popup_blocker)
	* #### [Rebuy](openholdem/chapters/preferences/rebuy)
	* #### [Replay frames](openholdem/chapters/preferences/replayframes)
	* #### [Scraper](openholdem/chapters/preferences/scraper)
	* #### [Stealth](openholdem/chapters/preferences/obscurepreferences)
	* #### [Table positioner](openholdem/chapters/preferences/table_positioner)
	* #### [Validator](openholdem/chapters/preferences/validator)
* ### Formula editor
	* #### [Formula editor](openholdem/chapters/formula_editor/formulaeditor)
	* #### [Hand list editor](openholdem/chapters/formula_editor/hand_list_editor)
	* #### [Debug-tab](openholdem/chapters/formula_editor/debug_tab)
	* #### [f$test](openholdem/chapters/formula_editor/f_test)
	* #### [OpenPPL mode](openholdem/chapters/formula_editor/openppl_mode)
* ### ManualMode
	* #### [ManualMode](openholdem/chapters/manualmode/manualmode)
* ### OHreplay
	* #### [Replay frames](openholdem/chapters/replayframes/replayframes)
	* #### [OHreplay](openholdem/chapters/ohreplay/ohreplay)
* ### Poker tracker
	* #### [Poker tracker](openholdem/chapters/pokertracker/pokertracker)
<br>

## Table maps
* ### Introduction
	* #### [Creating a table map](openholdem/chapters/tablemaps/tablemap)
	* #### [Connecting openscrape to the table](openholdem/chapters/tablemaps/connectopenscrapetothetable)
	* #### [Familiarizing yourself with openscrape](openholdem/chapters/tablemaps/familiarizingwithopenscrape)
* ### Scraping in practice
	* #### [Seated, active, playing](openholdem/chapters/scraping_in_practice/seated_active_playing)
	* #### [Starting a new map](openholdem/chapters/scraping_in_practice/starting_a_new_map)
	* #### [Getting started](openholdem/chapters/scraping_in_practice/getting_started)
	* #### [Hashing images](openholdem/chapters/scraping_in_practice/hashing_images)
	* #### [Collecting fonts](openholdem/chapters/scraping_in_practice/fontcollectingexample)
	* #### [How to create a table map](openholdem/chapters/scraping_in_practice/howtocreateatablemap)
	* #### [Interface-buttons explained](openholdem/chapters/scraping_in_practice/interface_buttons_explained)
	* #### [Interpreting titletext](openholdem/chapters/scraping_in_practice/interpreting_titletext)
* ### Expert tricks
	* #### [Scraping &quot;10&quot; as T](openholdem/chapters/expert_tricks/scraping_10_as_ten)
	* #### [Scraping cents and dollars](openholdem/chapters/scraping_in_practice/scraping_dollars_and_cents)
	* #### [Scraping non-standard titles](openholdem/chapters/expert_tricks/scraping_non_standard_titles)
	* #### [Defining the game-type](openholdem/chapters/scraping_in_practice/setting_the_game_type_to_nolimit)
	* #### [Scraping fonts which are glued together](openholdem/chapters/expert_tricks/scraping_fonts_which_are_glued_together)
	* #### [Scraping blinking fonts and nameplates](openholdem/chapters/expert_tricks/scraping_blinkiung_fonts_and_nameplates)
* ### Technical reference
	* #### [Size records](openholdem/chapters/tablemaps/sizerecords)
	* #### [Region records](openholdem/chapters/tablemaps/regionrecords)
	* #### [Symbol records](openholdem/chapters/tablemaps/symbolrecords)
	* #### [Font records](openholdem/chapters/tablemaps/fontrecords)
	* #### [Hash point records](openholdem/chapters/tablemaps/hashpointrecords)
	* #### [Hash records](openholdem/chapters/tablemaps/hashrecords)
	* #### [Image records](openholdem/chapters/tablemaps/imagerecords)
<br>

## The bot-logic
* ### Built-in symbols
	* #### [Symbols](openholdem/chapters/symbols/symbols)
	* #### [The multiplexer-engine](openholdem/chapters/symbols/multiplexer)
	* #### [Symbols poker tracker 4](openholdem/chapters/symbols/symbols_pokertracker)
	* #### [Starting hand ranking](openholdem/chapters/handrank/handrank)
* ### OH-script
	* #### [Syntax](openholdem/chapters/oh_script/oh_script_syntax)
	* #### [Hand lists](openholdem/chapters/handlists/handlists)
* ### OH-script explained
	* #### [Prwin and versus](openholdem/chapters/oh_script_explained/prwin_and_versus)
	* #### [Iterations and standard deviations for prwin](openholdem/chapters/oh_script_explained/iterations_and_standard_deviations)
	* #### [ICM - the independent chip model](openholdem/chapters/oh_script_explained/icm_explained)
	* #### [Pokerval explained](openholdem/chapters/oh_script_explained/pokerval_explained)
	* #### [Memory symbols](openholdem/chapters/memory_symbols/memory_symbols)
	* #### [Rankbits](openholdem/chapters/oh_script_explained/rankbits_explained)
* ### Winngys hand strength library
	* #### [Handstrength symbols](openholdem/chapters/oh_script_explained/handstrength_library)
	* #### [Myhand explained](openholdem/chapters/symbols/myhand_explained)
<br>

## User-dll
* ### [About User-dll](openholdem/chapters/dll/dll)
* ### Dll-tutorial
	* #### [Compiling the first dll](openholdem/chapters/dll_tutorial/part_a_compiling_the_first_dll)
	* #### [Basic overview over the dll structure and examples](openholdem/chapters/dll_tutorial/part_b_basic_overview)
	* #### [Setting up the *.ohf file for dll use](openholdem/chapters/dll_tutorial/part_c_setting_up_ohf_for_dll)
	* #### [Using prw1326](openholdem/chapters/dll_tutorial/part_e_using_prw1326)
<br>

## Openholdem extensions
* ### [Mouse-dll](openholdem/chapters/extensions/mousedll)
* ### [Keyboard-dll](openholdem/chapters/extensions/keyboarddll)
* ### [Pokertracker-query-definitions-dll](openholdem/chapters/extensions/pokertracker_query_definitions_dll)
* ### [Chat](openholdem/chapters/chat/chat)
<br>

## Real-money botting
* ### Automation
	* #### [Automation](openholdem/chapters/automation/automation)
	* #### [Planning a hopper](openholdem/chapters/automation/planning_a_hopper)
	* #### [Autoit - the language of choice](openholdem/chapters/automation/autoit)
	* #### [Scout - an open-source hopper](openholdem/chapters/automation/scout)
	* #### [Avoid race conditions](openholdem/chapters/automation/avoidraceconditions)
	* #### [Setting process cpu afinity](openholdem/chapters/automation/settingprocesscpuafinity)
	* #### [Setting windows classic theme](openholdem/chapters/automation/setting_windows_classic_theme)
	* #### [Rebuys](openholdem/chapters/automation/rebuys)
	* #### [Handling popup windows](openholdem/chapters/automation/handling_popup_windows)
	* #### [Table changes in mtts](openholdem/chapters/automation/table_changes_in_tournaments)
### Stealth
* #### [About Stealth](openholdem/chapters/stealth/stealth)
* #### [Your worst enemy](openholdem/chapters/stealth/your_worst_enemy)
* #### [Casino security levels](openholdem/chapters/stealth/colour_coded_pokersites)
* #### [The grand plan](openholdem/chapters/stealth/the_grand_plan)
* Single system configuration
	* #### [Single system configuration](openholdem/chapters/stealth/singlesystemconfiguration)
	* #### [Casino software](openholdem/chapters/stealth/casinosoftware)
	* #### [Ninja setup](openholdem/chapters/stealth/ninjafolders)
	* #### [Stealth preferences](openholdem/chapters/stealth/obscurepreferences)
	* #### [Ini-files and registry](openholdem/chapters/stealth/registry)
	* #### [Rootkits](openholdem/chapters/stealth/rootkits)
* Dual system configuration
	* #### [Dual system configuration](openholdem/chapters/stealth/dualsystemconfiguration)
	* #### [Virtualization](openholdem/chapters/stealth/vmware)
	* #### [Bring](openholdem/chapters/stealth/bring)
<br>

## Various topics
* #### [Outdated features and known incompatibilities](openholdem/chapters/outdated_featurees_and_incompatibilities/incompatibilities)
* #### [Contributing to the manual](openholdem/chapters/contributing_to_the_manual/contributing_to_the_manual)
<br>
<br>

<figure>
<img src="openholdem/openholdem.jpg" />
</figure>