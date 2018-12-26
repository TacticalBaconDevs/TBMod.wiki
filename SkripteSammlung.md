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

##TB Persistence in 3DEN Editor laden<br>
`private _number = 1;
{
    _x params ["_classname", "_pos", "_dir", "_up","_sim", "_name"];

    private _obj = create3DENEntity ["Object", _classname, ASLToATL _pos];
        
    _obj setVectorDirAndUp [_dir, _up];
    _obj setPosASL _pos;

    if (!_sim) then {_obj enableSimulationGlobal false};
}
forEach ((profileNamespace getVariable [format ["TB_persistence_%1", _number], [[], [], [], []]]) select 2);

{
    _x params ["_class", "_pos", "_dir", "_up", "_sim", "_vanillaCargo", "_aceCargo", "_dmg", "_ammo", "_fuel", "_crew", "_name"];
    
    private _vehicle = create3DENEntity ["Object", _class, ASLToATL _pos, (_crew select 1) isEqualTo []];
            
        
    _vehicle setVectorDirAndUp [_dir, _up];
        
    if !(_dmg isEqualTo []) then {
        {
            _vehicle setHitPointDamage [_x, (_dmg select 1) select _forEachIndex];
        }
            forEach (_dmg select 0);
    };
        
    { _vehicle setMagazineTurretAmmo _x} forEach _ammo;

    _vehicle setFuel _fuel;
        
    if (!_sim) then {_vehicle enableSimulationGlobal false};
} forEach ((profileNamespace getVariable [format ["TB_persistence_%1", _number], [[], [], [], []]]) select 3);<br>
`
