## Phone list search

* Request
````
%% receive:
<iq from="base@54.255.140.120/res" id="5244001" type="set">
    <search xmlns="jabber:iq:aft_search" search_type="contact_phone_list">
        13837125213,13598032758,15041129527, ...
    </search>
</iq>
````

* Response( if result is empty, json is {"people":[]}
````
<iq xmlns="jabber:client" from="baseJID@54.255.140.120" to="baseJID@54.255.140.120/Res" type="result" id="5244001">
    <search xmlns="aft:search-phone" search_type="contact_phone_list">
        {"people":[{"13837125213":"uuid@54.255.140.120"},{"15041129527":"uuid@54.255.140.120"}]}
    </search>
</iq>
````