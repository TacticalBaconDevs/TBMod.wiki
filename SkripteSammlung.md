## SafeStart
-> Starten - GLOBAL ausführen:<br>
`[true] spawn TB_fnc_safe`<br>
-> Beenden - GLOBAL ausführen:<br>
`[false] spawn TB_fnc_safe`

## ZeusGruppe von der Karte verschwinden (Bluefortrack)
-> Ausblenden - LOKAL ausführen:<br>
`(group player) setVariable ["ace_map_hideBlueForceMarker", true, true]`<br>
-> (Wieder)Einblenden - LOKAL ausführen:<br>
`(group player) setVariable ["ace_map_hideBlueForceMarker", false, true]`

## GruppenID setzen
-> Person direkt anschauen und davorstehen - LOKAL ausführen:<br>
`cursorObject setGroupIdGlobal ["Alpha"]`

## Als Tier spawnen
-> LOKAL ausführen - TIER außer Fische -> https://community.bistudio.com/wiki/Arma_3_CfgVehicles_Animals<br>
    `_tier = createAgent ["Fin_random_F", getPos player, [], 5, "CAN_COLLIDE"]; _tier setVariable ["BIS_fnc_animalBehaviour_disable", true]; BACK = player; selectPlayer _tier;`<br>
-> wieder zurück LOKAL ausführen:<br>
`selectPlayer BACK`

## Aktive Spielerradare erkennen
-> Starten - LOKAL ausführen:<br>
    `[] spawn {TB_checkRadar = true;
    waitUntil {
        private _msg = "Aktiver Radar:";
        {
            if (isVehicleRadarOn (vehicle player)) then {
                _msg = format ["%1\n%2 - %3", _msg, name _x, getText (configFile >> "CfgVehicles" >> typeOf (vehicle player) >> "displayName")];
            };
       } forEach allPlayers;
        if (_msg != "Aktiver Radar:") then {hintSilent _msg} else {hintSilent ""};
        uiSleep 2;
        !TB_checkRadar
    }};`<br>
-> ENDE - LOKAL ausführen:<br>
`TB_checkRadar = false`

## KI nicht fliehen lassen
`{_x allowFleeing 0} forEach allGroups;`

## TB Persistence in 3DEN Editor laden<br>
<<< folgt >>>