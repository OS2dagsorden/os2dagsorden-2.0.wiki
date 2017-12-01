Usually committees are created during meeting import.  But if _Os2dagsorden Importer module_ is enabled committees can be imported from XML file. In this case on OS2Dagsorden settings page need to add  XML file URL . 

Go to ****/admin/config/os2web/settings**** , open fieldset  _Acadre Service importer Integration settings_ and add XML files URL.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20Meeting%20Commitees/Importer_settings.JPG)

All committees are stored into Committee taxonomy (os2web_meetings_tax_committee) ****/admin/structure/taxonomy/os2web_meetings_tax_committee****
![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20Meeting%20Commitees/committee_list.JPG)

### Joined committees
Committees can be found  by  committee SubID (came from ESDH system) or by  name.  

Each committee in Drupal can have several subIDs, so we can import meetings have different committee IDs in ESDH system into one committee  in Drupal. 

For example in Drupal  we have Arbejdsmarkedsudvalget committee  with SubID  54 and 80. In this case all meetings which have committeeID 54 or 80 will be imported into Arbejdsmarkedsudvalget committee 

List of existing committees with SubIDs (shown in the brackets near committee name) can see on this page /admin/structure/taxonomy/os2web_meetings_tax_committee

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20Meeting%20Commitees/joined_committees.jpg)

**Import property**

In Acadre import we 2 ability for determinate list of committees, approved for publishing (see OS2Web settings page /admin/config/os2web/settings):
1. To use Comma separated list of approved committees 
1. To use positive committees list


![](https://github.com/os2dagsorden/os2dagsorden-2.0/raw/master/images/screen_shot_2017-06-22_at_20.53.07.png)

**Active property**

If committee has Active property, it accessible in meeting search form  and users can subscribe/unsubscribe to this committee

**Import status** property using to set up meetings status during import. If committee has "unpublished"  value in this field, all new meetings in this commitee will be imported with unpublished status

### Subscribe/Unsubsrcibe to commitees
 On user settings page user can subscribe to committees or unsubscribe from. Click button MINE INDSTILLINGER button in top of page.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20Meeting%20Commitees/user_settings_page.JPG)

On this page move committee from right column into needed box in left column.

![](https://github.com/OS2dagsorden/os2dagsorden-2.0/blob/master/images/Os2dagsorden%20Meeting%20Commitees/subscribe_commitee.jpg)


