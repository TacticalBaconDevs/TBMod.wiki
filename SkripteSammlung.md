Weitere Skripte: https://github.com/TacticalBaconDevs/TBMod/blob/master/infos/debugCode.sqf

***

## SafeStart
`#safe`-> in den Chat on/off toggle oder `#safe 1` für an `#safe 0` für aus

***

## ZeusGruppe von der Karte verschwinden (Bluefortrack)
-> Ausblenden - LOKAL ausführen: 
```SQF
(group player) setVariable ["ace_map_hideBlueForceMarker", true, true]
```
-> (Wieder)Einblenden - LOKAL ausführen: 
```SQF
(group player) setVariable ["ace_map_hideBlueForceMarker", false, true]
```

***

## GruppenID setzen
-> Person direkt anschauen und davorstehen - LOKAL ausführen: 
```SQF
cursorObject setGroupIdGlobal ["Alpha"]
```

***

## Als Tier spawnen
-> LOKAL ausführen - TIER außer Fische -> https://community.bistudio.com/wiki/Arma_3_CfgVehicles_Animals
```SQF
_tier = createAgent ["Fin_random_F", getPos player, [], 5, "CAN_COLLIDE"]; 
_tier setVariable ["BIS_fnc_animalBehaviour_disable", true]; 
BACK = player; selectPlayer _tier;
```

-> wieder zurück LOKAL ausführen:
```SQF
selectPlayer BACK
```

***

## Aktive Spielerradare erkennen
-> Starten - LOKAL ausführen:<br>
```SQF
[] spawn {TB_checkRadar = true;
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
    }};
```

-> ENDE - LOKAL ausführen:
```SQF
TB_checkRadar = false
```

***

## KI nicht fliehen lassen
```SQF
{_x allowFleeing 0} forEach allGroups;
```

***

## Heli Missions Start
```SQF
if(isServer) then {
    private _groups = [alpha,bravo,charlie,delta];
    private _helis = [alphaheli,bravoheli,charlieheli,deltaheli];
    if (count _groups != count _helis) then {
        (format ["[TBMod] Anzahl Groups/Heli unterschiedlich"]) remoteExecCall ["systemChat"];
    }else{
        {
            _index = _forEachIndex;
            {_x moveInCargo (_helis # _index)} forEach units (_groups # _index); 
        } forEach _helis;
    };
};
```
